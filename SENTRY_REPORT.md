# Домашнее задание 16. Платформа мониторинга Sentry

## Задание 1. Projects

В Sentry Cloud выполнен вход через GitHub. В рабочей области создан учебный проект `netology-python` с платформой Python.

![Список проектов Sentry Cloud](https://github.com/user-attachments/assets/e4fd74e8-b94b-4aac-bebf-6a4ea5538bb2)

## Задание 2. Тестовое событие и Resolved

Тестовое исключение отправлено через Python SDK. В текущем интерфейсе Sentry предлагает проверить проект отправкой исключения из SDK. В карточке проблемы `NETOLOGY-PYTHON-1` видны тип `RuntimeError`, сообщение, среда выполнения CPython и трассировка стека.

![Stack Trace исключения RuntimeError](https://github.com/user-attachments/assets/0c125745-a6ed-453f-bf24-b3eba150b1e7)

Проблема переведена в статус **Resolved**. В списке проекта использован запрос `is:resolved`.

![Решённая проблема в списке проекта](https://github.com/user-attachments/assets/17b104e0-8b57-49ab-bdee-072c47321705)

## Задание 3. Оповещение

В разделе **Monitors → Alerts** создано правило для всех проблем проекта `netology-python` и всех окружений. Сохранены стандартные условия, в том числе создание новой проблемы. В качестве получателя уведомления выбран участник проекта, который выполняет задание.

После настройки отправлено второе исключение `ValueError` с текстом `Netology Sentry 16 — email alert test`. Sentry зарегистрировал новую проблему `NETOLOGY-PYTHON-2`. В списке правил появилась отметка о недавнем срабатывании с действием **Email**.

Письмо получено. В теле уведомления указаны проект `netology-python`, исключение `ValueError` и идентификатор события `877b11fe3f1441a882072553275f5001`. Идентификатор совпадает с тестовым событием в Sentry.

![Тело письма Sentry о новой проблеме NETOLOGY-PYTHON-2](https://github.com/user-attachments/assets/e431ddb1-0b81-4718-851a-d354fce6d4d1)
