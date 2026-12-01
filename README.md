# qa-swapi-test-suite

Test suite для API SWAPI (Star Wars API), выполненный в Postman.

**Покрыто:** smoke-проверка эндпоинтов, поиск по имени (Query-параметр `search`), пагинация, негативный кейс — API принимает неподдерживаемый параметр `gender` без ошибки.

## Стек

- Postman (запросы, тесты в таблице Tests)
- SWAPI — публичный Star Wars API: https://swapi.dev/

## Как запустить

1. Склонируйте репозиторий или скачайте файлы.
2. Откройте Postman → **Import** → выберите `SWAPI_Collection.json`.
3. Откройте любой запрос и нажмите **Send** — во вкладке **Test Results** увидите результаты проверок.

## Проверенные запросы

### 1. Список персонажей (без параметров)

- Метод: `GET`
- URL: `https://swapi.dev/api/people/`
- Ожидаемый результат: `200 OK`, в ответе поля `count`, `next`, `previous`, `results`.

### 2. Поиск по имени (search)

- Метод: `GET`
- URL: `https://swapi.dev/api/people/?search=Skywalker`
- Ожидаемый результат: `200 OK`, `count = 3`, все имена содержат «Skywalker».

### 3. Поиск + фильтр по полу (негативный кейс)

- Метод: `GET`
- URL: `https://swapi.dev/api/people/?search=Skywalker&gender=female`
- Наблюдение: сервер возвращает `200 OK`, но **игнорирует** параметр `gender` — в выдаче есть персонажи с `gender: "male"`.
- Вывод: API принимает неизвестные параметры без ошибки. Задокументировано как ограничение API.

## Screenshot

<img width="3440" height="1440" alt="#8 (0)" src="https://github.com/user-attachments/assets/f0257352-c718-4fe1-943e-8b229d69374b" />
<img width="2586" height="325" alt="#8 (1)" src="https://github.com/user-attachments/assets/42a0b4fb-3bd6-48de-a913-505c47e73c29" />
<img width="2575" height="333" alt="#8 (2)" src="https://github.com/user-attachments/assets/7d763379-7298-4711-a38e-de105c0871f7" />
<img width="2189" height="1393" alt="#8 (3)" src="https://github.com/user-attachments/assets/1db5ed0b-78c2-4fa1-bc8b-921b8a7a0861" />
<img width="2181" height="1392" alt="#8 (4)" src="https://github.com/user-attachments/assets/0125a89e-6ba7-4de5-b162-ef100b4fa1ea" />



## License

MIT
