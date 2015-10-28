## Структура відповідей

API завжди відповідає у форматі JSON.

Відповідь складається із трьох частин - статус, дані, помилки.

#### Повний JSON

```json
{
   "status": "value",
   "messages": [
      "value",
      "value",
      ...
   ],
   "data": [
   {
      "key": "value",
      "key": "value",
      ...
   },
   {
      "key": "value",
      "key": "value",
      ...
   },
   ...
   ]
}
```
## Приклади відповідей

#### Відділення у Вишгороді

Звертаємось до API за такою адресою: http://api.smartdelivery.com.ua/v1/houses?city=вишгород

```json
{
    "status": "success",
    "messages": [],
    "data": [
        {
            "title": "Відділення №1: вул. Кургузова, 14",
            "phones": "(044) 323-0-222",
            "latitude": "50.577847741654000",
            "longitude": "30.475237369537000",
            "service_title": "Нова пошта",
            "service_alias": "novaposhta",
            "city_title": "Вишгород"
        },
        {
            "title": "Відділення №2 (до 30 кг): вул. Київська, 2",
            "phones": "(044) 323-02-22",
            "latitude": "50.574159000000000",
            "longitude": "30.488620000000000",
            "service_title": "Нова пошта",
            "service_alias": "novaposhta",
            "city_title": "Вишгород"
        },
        {
            "title": "Відділення № 3 ( до 30 кг на одне місце): просп. Тараса Шевченко, 2д",
            "phones": "0-800-500-609",
            "latitude": "50.581055390000000",
            "longitude": "30.489709740000000",
            "service_title": "Нова пошта",
            "service_alias": "novaposhta",
            "city_title": "Вишгород"
        },
        {
            "title": "Поштомат №1: вул. Шолуденка, 6в",
            "phones": "0-800-500-609",
            "latitude": "50.588804000000000",
            "longitude": "30.491974000000000",
            "service_title": "Поштомати Приватбанку",
            "service_alias": "privatbank",
            "city_title": "Вишгород"
        }
    ]
}
```

#### Приклад помилки: непідтримувана мова

Звертаємось до API за такою адресою: http://api.smartdelivery.com.ua/v1/cities?language=kz
Відповідь повертається у стандартному форматі JSON.

```json
{
    "status": "fail",
    "messages": [
        "unknown language"
    ]
}
```

## Помилки

Всі помилки, які може повернути API у разі помилок у запиті:

| Помилка            | Що це означає |
| ------------------ | ---------------------------------- |
| action not defined | не вказана команда                 |
| unknown action     | вказана команда не існує           |
| unknown language   | вказана мова не підтримується      |
| unknown service alias  | вказано непідтримуваний аліас сервісу |
| city not defined   | не вказано місто                   |
| city not found     | вказаного міста немає у базі даних |