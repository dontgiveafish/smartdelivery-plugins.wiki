**Постійна адреса Smartdelivery API:**
http://smartdelivery.in.ua/api


**Шаблон запиту до API:**

http://smartdelivery.in.ua/api/action[/param1/value1][/param2/value2][/param3/value3]
Де _action_ це команда, _param#_ це уточнювальний параметр, _value#_ це його значення.


**Також працює канонічний варіант запиту:**

http://smartdelivery.in.ua/api/action[?param1=value1][&param2=value2][&param3=value3]

**Приклади запитів:**

http://smartdelivery.in.ua/api/services/format/xml
http://smartdelivery.in.ua/api/houses/city/Тернополь/type/full

### Команди

У шаблонах запитів до API команда вказана як _action_. Наразі чинний список команд: 
* **services** — список сервісів
* **cities** — список міст, які є у базі даних. В кожному з міст є хоча б одне віділення якогось сервісу
* **houses** — список відділень у місті. Обов'язковий уточнювальний параметр city, необов'язковий уточнювальний параметр onlyservices

### Уточнювальні параметри



| Параметр        | Можливі значення  |
| --- | --- |
| format | json(за замовчуванням), xml |
| type | short(за замовчуванням), full |
| language | ua(за замовчуванням), ru, `планується en` |
| city | вільне значення |
| onlyservices | список внутрішніх кодів сервісів smartdelivery, наприклад: "SNP" тільки для Нової Пошти, "SAL,SNP" тільки для Автолюксу і Нової Пошти |