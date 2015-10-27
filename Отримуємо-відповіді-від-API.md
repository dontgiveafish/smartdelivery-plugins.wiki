API може відповідати у двох форматах: JSON(за замовчуванням) та XML.
Відповідь може бути сформована за двома типами: скороченим(за замовчуванням) і повним.

В будь-якому випадку(з можливих чотирьох) відповідь складається із трьох частин - статус, дані, помилки.

## Структура відповідей

#### Скорочений JSON

```json
{
   "status": "value",
   "messages": [
      "value",
      "value",
      ...
   ],
   "data": [
      "value",
      "value",
      ...
   ]
}
```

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

#### Скорочений XML

```xml
<?xml version="1.0" encoding="utf-8"?>
<response>
   <status>value</status>
   <messages>
      <item>value</item>
      <item>value</item>
      ...
   </messages>
   <data>
      <item>value</item>
      <item>value</item>
      ...
   </data>
</response>
```

#### Повний XML
```xml
<?xml version="1.0" encoding="utf-8"?>
<response>
   <status>value</status>
   <messages>
      <item>value</item>
      <item>value</item>
      ...
   </messages>
   <data>
      <item key="value" key="value" ... ></item>
      <item key="value" key="value" ... ></item>
      ...
   </data>
</response>
```

## Приклади відповідей

#### Список сервісів у скороченому XML

Звертаємось до API за такою адресою: http://smartdelivery.in.ua/api/services/type/short/format/xml

``` xml
<?xml version="1.0" encoding="utf-8"?>
<response>
   <status>success</status>
   <messages></messages>
   <data>
      <item>Нова пошта</item>
      <item>Автолюкс</item>
   </data>
</response>
```

#### Відділення у Вишгороді, повний xml

Звертаємось до API за такою адресою: http://smartdelivery.in.ua/api/houses/city/Вышгород/type/full/language/ru/format/xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<response>
   <status>success</status>
   <messages></messages>
   <data>
      <item service="Нова пошта" title="Отделение №1: ул. Кургузова, 14" phones="(044) 323-0-222" latitude="50.5782944" longitude="30.4752437" last_update="2014-08-19 22:34:09"></item>
      <item service="Нова пошта" title="Отделение №2 (до 30 кг): ул. Киевская, 2" phones="(044) 323-02-22" latitude="50.5741590" longitude="30.4752437" last_update="2014-08-19 22:34:09"></item>
      <item service="Автолюкс" title="ул. Грушевского, 6-а" phones="+38 095 284 39 06" latitude="50.5881440" longitude="30.4876990" last_update="2014-08-27 15:12:06"></item>
   </data>
</response>
```

#### Помилка: невідомий формат

Звертаємось до API за такою адресою: http://smartdelivery.in.ua/api/cities/format/yaml
Відповідь повертається у стандартному форматі JSON.

```json
{
   "status": "fail",
   "messages": [
      "unknown format"
   ],
   "data": []
}
```

## Помилки

Всі помилки, які може повернути API у разі помилок у запиті:

| Помилка            | Що це означає |
| ------------------ | ---------------------------------- |
| action not defined | не вказана команда                 |
| unknown action     | вказана команда не існує           |
| unknown format     | вказаний формат відповіді не існує |
| unknown language   | вказана мова не підтримується      |
| unknown service alias given   | вказано непідтримуваний аліас сервісу |
| city not defined   | не вказано місто                   |
| city not found     | вказаного міста немає у базі даних |