Сервер имеет RESTful api для доступа к ресурсам, на 12.12.2016 сервер запущен на [heroku](reservation-api.herokuapp.com)
API имеет следующие точки доступа:

1. `/resources`

2. `/reservations`

3. `/reservations/<int:reservation_id>`

4. `/reservation/token/<token>`

Все аргументы запроса передаются в URL параметрах, а ответ получается в формате json 

### Resources
Для получения списка ресурсов нужно отправить GET со следующими параметрам:

    'id': Integer - [опциональный] id ресурса
    'model': String - [опциональный] название модели
    'available': Boolean - [опциональный] доступно ли на данный момент
    'type': String - [опциональный] тип ресурса(mcu или simulator)

Поиск производится с учетом указанных параметров, например, если указана model и avalable, то мы получим все доступные ресурсы указанном модели.

Коды возврата: `NOT_FOUND, BAD_REQUEST, OK`

Возвращаемый результат: список из json объектов, каждый из которых представляет следующую структуру:

    {
    'id': Integer,
    'model': String,
    'available': Boolean,
    'type': String
    }