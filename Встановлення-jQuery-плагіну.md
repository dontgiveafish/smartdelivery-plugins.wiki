Щоб smartdelivery API запрацював у вас на сайті, можна встановити на ньому спеціальний jQuery плагін.

Для цього має бути підключені бібліотеки – **jQuery**, **Google Maps API** та два файли самого плагіну – код у javascript-файлі та таблицю стилів css.

Цей код можна розмістити у тег HEAD вашої веб-сторінки:

```html
<!-- jquery & google maps -->
<script src="http://code.jquery.com/jquery-latest.min.js" type="text/javascript"></script>
<script src="http://maps.google.com/maps/api/js?sensor=false" type="text/javascript"></script>
<!-- smartdelivery plugin -->
<script src="http://smartdelivery.in.ua/public/jquery-plugin/smartdelivery.js" type="text/javascript"></script>
<link href="http://smartdelivery.in.ua/public/jquery-plugin/smartdelivery.css" rel="stylesheet" type="text/css">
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