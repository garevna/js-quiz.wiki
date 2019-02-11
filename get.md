## :mortar_board: get()

Используем встроенную функцию **`require`** для подключения пакета **`express`**

**`express`** создает объект приложения ( традиционно именуемый **`app`** )

```javascript
const express = require ( express )
const app = express()
```

Созданный нами объект **`app`** имеет метод **`get()`**

Этот метод позволяет связать определенный маршрут с колбэком ( или несколькими колбэками )

```javascript
app.get ( route, callback )
```

При переходе по маршруту `route` будет вызван переданный нами колбэк `callback`

Функция-колбэк получит два аргумента ( поэтому при ее объявлении у нее должно быть два формальных параметра )

Первый аргумент - объект запроса ( `request` )

Второй аргумент - объект ответа ( `response` )

```javascript
app.get( '/users', function( request, response ) {
    response.sendFile(__dirname + '/public/data/users.json')
})
```