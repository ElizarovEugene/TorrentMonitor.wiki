Noscript блочит часть запросов нужно добавить больше прав сайту с торрент монитором.
Заходите в Noscript - настройки - дополнительно - ABE - набор правил SYSTEM и добавляем строку для сайта с монитором.
К примеру было:
```
Site LOCAL
Accept from LOCAL
Deny
```
Делаем:
```
Site LOCAL
Accept from LOCAL
Accept ALL from *.webmoney.ru
Deny
```
(c)sonicby