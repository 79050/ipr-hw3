# ДЗ №3 по ИПР. Docker, 4 балла

[Условие задания](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_3)

## Сборка и запуск

Из корня репозитория выполните:

```sh
docker build -t ipr-hw3 .
docker run -d --name ipr-hw3 -p 127.0.0.1:8080:8000 -e GREETING="Привет из Docker!" ipr-hw3
```

Приложение использует SQLite. Порт 8080 на компьютере перенаправляется на порт 8000 контейнера. Переменная `GREETING` задаёт поле `greeting` в ответах.

## Проверка и логи

```sh
curl -fsS --retry 10 --retry-all-errors --retry-delay 1 http://127.0.0.1:8080/readyz && printf '\n'
curl -fsS http://127.0.0.1:8080/ && printf '\n'
curl -fsS -X POST http://127.0.0.1:8080/increment && printf '\n'
curl -fsS http://127.0.0.1:8080/ && printf '\n'
docker logs ipr-hw3 2>&1 | tee docker.log
```

В свежем контейнере первый GET возвращает `count: 0`. POST увеличивает счётчик до 1. Повторный GET возвращает 1. В первых трёх ответах поле `greeting` содержит строку из переменной окружения. Запрос к `/readyz` возвращает HTTP 200.

## Отчёт о проверке

Образ собрался и запустился в [GitHub Actions](https://github.com/79050/ipr-hw3/actions/runs/45068628083/job/137350342646). Контейнер принимал запросы через опубликованный порт 8080. Проверка подтвердила:

| Запрос | HTTP | Результат |
| --- | --- | --- |
| `GET /readyz` | 200 | `status: ready`, `storage: sqlite` |
| `GET /` | 200 | `count: 0` |
| `POST /increment` | 200 | `count: 1` |
| `GET /` | 200 | `count: 1` |

Все три ответа со счётчиком содержали `greeting: Привет из Docker!`. Вывод `docker logs ipr-hw3` приложен в [docker.log](docker.log).

После проверки контейнер можно удалить командой `docker rm -f ipr-hw3`.
