# Встановлення плагіну

Щоб діалог Smartdelivery запрацював у вас на сайті, треба встановити на ньому спеціальний jQuery плагін.

Для цього має бути підключені бібліотеки – **jQuery**, **Google Maps API** та два файли самого плагіну – код у javascript-файлі та таблицю стилів css.

Цей код можна розмістити у тег HEAD вашої веб-сторінки:

```html
<!-- jquery & google maps -->
<script src="http://code.jquery.com/jquery-latest.min.js" type="text/javascript"></script>
<script src="http://maps.google.com/maps/api/js?sensor=false" type="text/javascript"></script>
<!-- smartdelivery plugin -->
<script src="http://static.smartdelivery.com.ua/v1/dialog/smartdelivery.js" type="text/javascript"></script>
<link href="http://static.smartdelivery.com.ua/v1/dialog/smartdelivery.css" rel="stylesheet" type="text/css">
```

Стандартний код запуску плагіна можна розмістити у тег HEAD вашої веб-сторінки, або наприкінці тегу BODY. В цьому прикладі плагін буде працювати наступним чином – коли користувач натисне на _#smartdelivery_, з'явиться форма smartdelivery і покаже склади міста, яке вказане у _#city_. Коли користувач натисне на склад, плагін запише його адресу у _#warehouse_.

```html
<script type="text/javascript">
$(function() {
   $('#smartdelivery').smartdelivery({
         'getCity': function() {
         return $('#city').val();
      },
      'onChange': function() {
         $('#warehouse').val($(this).smartdelivery('getHouse').t);
      },
   }); 
});
</script>
```

# Параметри

Параметри вказуються під час ініціалізації плагіну.

### Події

<table class="smaller-padding">
        <tr>
            <th>Параметр</th>
            <th>За замовчуванням</th>
            <th>Очікуваний тип</th>
            <th>Призначення</th>
        </tr>
        <tr>
            <td>getCity</td>
            <td>null</td>
            <td>function</td>
            <td><span style="font-weight: bold;">Обов'язковий параметр для роботи плагіну</span>.<br />До відкриття діалогу викликається ця функція, що має повертати назву міста.</td>
        </tr>
        <tr>
            <td>beforeShow</td>
            <td>null</td>
            <td>function</td>
            <td>Функція викликається до показу форми та запиту до API. Можна використовувати, наприклад, для індикації завантаження, показавши ajax-loader.</td>
        </tr>
        <tr>
            <td>onShow</td>
            <td>null</td>
            <td>function</td>
            <td>Функція викликається, коли запит до API виконано. Можна сховати ajax-loader :-)</td>
        </tr>
        <tr>
            <td>onChange</td>
            <td>null</td>
            <td>function</td>
            <td>Функція викликається, коли користувач обирає склад у списку або на мапі. Цю функцію можна використати, наприклад, для заповнення форми кошику</td>
        </tr>
        <tr>
            <td>afterHide</td>
            <td>null</td>
            <td>function</td>
            <td>Функція викликається після закриття форми.  Цю функцію також можна використати для заповнення форми кошику</td>
        </tr>
        <tr>
            <td>hideOnChange</td>
            <td>false</td>
            <td>boolean</td>
            <td>Цей параметр визначає, чи закриється форма, коли клієнт обере склад у списку або на мапі</td>
        </tr>
</table>

### Зовнішній вигляд

<table class="smaller-padding">
        <tr>
            <th>Параметр</th>
            <th>За замовчуванням</th>
            <th>Очікуваний тип</th>
            <th>Призначення</th>
        </tr>
        <tr>
            <td>language</td>
            <td>'ua'</td>
            <td>string(ua|ru|en)</td>
            <td>Мова інтерфейсу та дані про склади</td>
        </tr>
        <tr>
            <td>onlyServices</td>
            <td>[]</td>
            <td>array</td>
            <td>Масив внутришніх аліасів тільки тих сервісів, які треба показати. Якщо параметр залишити пустим, то будуть показані всі доступні сервіси</td>
        </tr>
        <tr>
            <td>dialogWidth</td>
            <td>null</td>
            <td>int</td>
            <td>Ширина діалогу, за замовчуванням це 80% ширини екрану</td>
        </tr>
        <tr>
            <td>dialogHeight</td>
            <td>null</td>
            <td>int</td>
            <td>Висота діалогу, за замовчуванням це 70% висоти екрану</td>
        </tr>
        <tr>
            <td>servicesWidth</td>
            <td>null</td>
            <td>int</td>
            <td>Ширина списку складів, за замовчуванняц це третина ширини діалогу. Мапа заповнює все вільне місце автоматично</td>
        </tr>
        <tr>
            <td>staticHref</td>
            <td>http://static.smartdelivery.com.ua/v1/</td>
            <td>string</td>
            <td>Посилання на директорію зі статичними файлами. Детальніше про це у частині про зовнішній вигляд діалогу</td>
        </tr>
</table>

# Методи

Ці методи можна використати для керування формою після ініціалізації.

<table class="smaller-padding">
        <tr>
            <th>Метод</th>
            <th>Виклик</th>
            <th>Призначення</th>
        </tr>
        <tr>
            <td>getHouse</td>
            <td style="white-space: nowrap;">$('#smartdelivery').smartdelivery('getHouse')</td>
            <td>Повертає об'єкт, в якому знаходяться дані про обраний користувачем склад. Детальніше про цей об'єкт у таблиці нижче</td>
        </tr>
        <tr>
            <td>show</td>
            <td style="white-space: nowrap;">$('#smartdelivery').smartdelivery('show')</td>
            <td>Показує форму</td>
        </tr>
        <tr>
            <td>hide</td>
            <td style="white-space: nowrap;">$('#smartdelivery').smartdelivery('hide')</td>
            <td>Ховає форму</td>
        </tr>
        <tr>
            <td>destroy</td>
            <td style="white-space: nowrap;">$('#smartdelivery').smartdelivery('destroy')</td>
            <td>Знищує об'єкт і його дані</td>
        </tr>
</table>

# Об'єкт з даними про склад

Плагін повертає об'єкт, в якому знаходяться дані про обраний користувачем склад. Це зроблено для того, щоб забезбечити максимальну комфортність для пристосування плагіну до кожного сайту.

З цими даними можна заповнити місто, назву сервісу, адресу та іншу контакну інформацію складу, або навіть поставити точку на мапі, щоб користувач був впевнений, що обрав саме той склад, який йому потрібен.

<table class="smaller-padding">
        <tr>
            <th>Параметр</th>
            <th>Приклад</th>
            <th>Значення</th>
        </tr>
        <tr>
            <td>city</td>
            <td>Киев</td>
            <td>Місто, в якому знаходиться склад</td>
        </tr>
        <tr>
            <td>service</td>
            <td>Нова пошта</td>
            <td>Сервіс, який обслуговує склад</td>
        </tr>
        <tr>
            <td>service_sdcode</td>
            <td>novaposha</td>
            <td>Внутрішній код smartdelivery для сервісу</td>
        </tr>
        
        <tr>
            <td>title</td>
            <td>Отделение №4: ул. Кричевского, 19, м. Житомирская (Святошин)</td>
            <td>Адреса складу</td>
        </tr>
        <tr>
            <td>phones</td>
            <td>(044) 323-02-22</td>
            <td>Телефони складу</td>
        </tr>
        <tr>
            <td>latitude</td>
            <td>50.4576890</td>
            <td>Широта, на якій знаходиться склад</td>
        </tr>
        <tr>
            <td>longitude</td>
            <td>30.3917820</td>
            <td>Довгота</td>
        </tr>

</table>