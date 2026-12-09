# Лабораторная работа №8. Redis и Kafka

Реестр студентов на Spring Boot: PostgreSQL хранит данные, Redis кеширует чтение по ID, Kafka передаёт событие о создании студента. Проект продолжает ЛР №7 и использует базу `registry_lab07`.

## Что выполнено

- В `StudentService` добавлены `@Cacheable` для `get`, `@CacheEvict` для `update` и `delete`, публикация `StudentCreated` в `create`.
- Готовый обработчик `StudentEventsKafka` отправляет событие после commit транзакции PostgreSQL и получает его через `@KafkaListener`.
- В самостоятельном задании TTL кеша изменён с 30 до 10 секунд.
- Исходные комментарии преподавателя сохранены.

## Запуск

Нужны JDK 21, PostgreSQL, Redis и Kafka 4.1.2. Используется Maven Wrapper. Команды приложения выполняются из корня проекта; Redis и Kafka работают в отдельных вкладках терминала.

PostgreSQL на macOS с Homebrew:

```sh
brew services start postgresql@17
/opt/homebrew/opt/postgresql@17/bin/pg_isready -h 127.0.0.1 -p 5432
```

База и роль — `registry_lab07`. Параметры подключения задаются через `LAB07_PG_URL`, `LAB07_PG_USER`, `LAB07_PG_PASSWORD`. Подготовка новой базы описана в методичке преподавателя.

Redis:

```sh
redis-server --bind 127.0.0.1 --port 6379 --save "" --appendonly no
```

Kafka после первоначальной настройки по методичке преподавателя (существующее хранилище повторно форматировать не нужно):

```sh
cd "$HOME/lab08-tools/kafka_2.13-4.1.2"
bin/kafka-server-start.sh config/lab08.properties
```

В IDEA запустите `01 Redis и Kafka` или выполните из корня проекта:

```sh
sh ./mvnw -pl registry spring-boot:run '-Dspring-boot.run.profiles=postgres,lab08'
```

Приложение доступно на `127.0.0.1:8080`, PostgreSQL — `5432`, Redis — `6379`, Kafka — `9092`. Перед POST дождитесь `partitions assigned` в Run. В PowerShell используйте `.\mvnw.cmd` и `curl.exe`.

## Проверка

Два быстрых GET должны дать одну новую строку `DB_READ studentId=1`. TTL сразу после запросов — около 10 секунд (если `LAB08_CACHE_TTL` не переопределён):

```sh
redis-cli -h 127.0.0.1 -p 6379 DEL lab08:students::1
curl -sS http://127.0.0.1:8080/api/students/1
printf '\n'
curl -sS http://127.0.0.1:8080/api/students/1
printf '\n'
redis-cli -h 127.0.0.1 -p 6379 TTL lab08:students::1
```

Через 11 секунд повторите TTL: ожидается `-2`. Следующий GET снова оставит `DB_READ`.

Для проверки обновления задайте в `requests/update-student.json` возраст, отличающийся от текущего. Выполните блок сразу: первый `EXISTS` должен вернуть `1`, после успешного PUT — `0`.

```sh
curl -sS http://127.0.0.1:8080/api/students/1
printf '\n'
redis-cli -h 127.0.0.1 -p 6379 EXISTS lab08:students::1
curl -i -X PUT -H 'Content-Type: application/json' --data-binary '@requests/update-student.json' http://127.0.0.1:8080/api/students/1
printf '\n'
redis-cli -h 127.0.0.1 -p 6379 EXISTS lab08:students::1
```

Создание студента (каждый POST добавляет новую запись):

```sh
curl -i -X POST -H 'Content-Type: application/json' --data-binary '@requests/student.json' http://127.0.0.1:8080/api/students
```

Ожидается HTTP 201. ID ответа должен совпасть с `studentId` в `KAFKA_SENT` и `KAFKA_RECEIVED`. Ошибка отправки обозначается `KAFKA_SEND_FAILED`; студент в PostgreSQL при этом уже сохранён.

## Полученные результаты

Проверены два GET с одним `DB_READ`, TTL 30 секунд и затем 10 секунд, повторное чтение после истечения кеша и удаление ключа после PUT. Возраст Anna Ivanova (ID 1) изменён с 20 на 24. Создана Nina Orlova (ID 5): HTTP 201, `KAFKA_SENT` и `KAFKA_RECEIVED` с `studentId=5`, `partition=0`, `offset=0`.

Контрольная запись из ЛР №7 — Mira Volkova, ID 4 — сохранена для следующих работ. После завершения остановите приложение и свои Redis/Kafka через Ctrl+C; базу PostgreSQL сохраните.
