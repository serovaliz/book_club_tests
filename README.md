# book_club_tests
![This is an image](/icons/Java.png)![This is an image](/icons/Gradle.png)![This is an image](/icons/Rest-Assured.png)![This is an image](/icons/Intelij_IDEA.png)![This is an image](/icons/JUnit5.png)![This is an image](/icons/Jenkins.png)![This is an image](/icons/Allure_Report.png)![This is an image](/icons/AllureTestOps.png)![This is an image](/icons/Telegram.png)

## Описание проекта
Учебный проект реализации автотестирования **REST API + UI**.<br/>
>В качестве объекта тестирования выбран сервис Book Club (https://book-club.qa.guru), предоставляющий API и веб-интерфейс для создания книжных клубов.<br/>

Сайт позволяет регистрироваться, авторизовываться, создавать клубы, оставлять отзывы на книги и обновлять профиль пользователя.

#### Особенности реализации тестового проекта
- Модели получаемых данных описаны с помощью библиотеки **Lombok**.
- Использован лямбда-подход для описания **Allure Step**.
- Настроена валидация ответов с помощью **JSON Schema**.
- Реализованы комбинированные тесты **[API + UI]** (например, создание клуба через API и проверка его отображения в UI).
- Настроены кастомные шаблоны `request.ftl` и `response.ftl` для красивого и информативного отображения логов запросов/ответов в Allure.
- Генерация тестовых данных через `Faker`.

## Список проверок, реализованных в автотестах
Тесты разбиты по **Features** (Login, Logout, Registration, Update User, Clubs, Reviews).

- [x] **Login**: Успешный логин, проверка JWT токенов
- [x] **Login**: Ошибки авторизации (пустой логин/пароль, невалидный логин)
- [x] **Logout**: Успешный выход из системы
- [x] **Logout**: Выход без токена и с невалидным токеном
- [x] **Registration**: Успешная регистрация пользователя
- [x] **Registration**: Обработка невалидного JSON и пустых/null значений
- [x] **Update User**: Успешное обновление профиля (имя, фамилия, email)
- [x] **Update User**: Ошибка 401 при обновлении без авторизации
- [x] **Clubs (API + UI)**: Создание клуба и проверка ошибки при неверной ссылке на Telegram
- [x] **Clubs (API + UI)**: Проверка формы создания клуба
- [x] **Clubs (API + UI)**: Владелец не может покинуть свой клуб
- [x] **Reviews (API + UI)**: Добавление отзыва в клуб и его проверка в веб-интерфейсе

#### Пример запуска из командной строки
```bash
gradle clean test
