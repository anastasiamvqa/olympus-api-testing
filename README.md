# 🏛️ Автоматизация тестирования API - Mythos Sandbox (Olympus)

Набор автотестов в **Postman** для проверки REST API интерактивной песочницы мифологии Древней Греции (*Mythos Sandbox API* от Артёма Русова). Проект демонстрирует построение E2E-сценариев, работу с переменными, Data-Driven тестирование (CSV) и проверку негативных кейсов.

* **Документация (Swagger UI):** [qasandbox.org](https://api.qasandbox.org/swagger/#/)
* **Публичный воркспейс в Postman:** [Открыть проект в Postman](https://www.postman.com/api-anast/workspace/progect-olympus-anastasia) *(для просмотра структуры папок и JS-тестов в браузере; для запуска тестов используйте импорт файлов из репозитория ниже)*
* **Стек:** Postman, JavaScript (Chai assertions), REST API, JSON, CSV

---

## 📁 Посмотреть файлы проекта (в один клик)

* 📄 **[Olympus.postman_collection.json](Olympus.postman_collection.json)** - основная коллекция запросов (38 запросов в 8 папках) со встроенными JavaScript-тестами (Chai assertions).
* ⚙️ **[Env_Anast_test.postman_environment.json](Env_Anast_test.postman_environment.json)** - файл окружения с переменными (`user_name`, `password`, `token`, `character_id` и др.).
* 📊 **[character_for_test_sort.csv](character_for_test_sort.csv)** - таблица с тестовыми данными (11 записей) для Data-Driven тестирования сортировки и фильтрации (открывается прямо на GitHub как интерактивная таблица).
* 🖼️ **[Папка screenshots/](screenshots/)** - скриншоты результатов прогона и проверок.

---

## 📸 Результаты прогона

#### Наполнение базы данных из CSV (Data-Driven Testing)
![Заполнение персонажами](screenshots/заполнение_персонажами.jpg)

#### Полный сквозной прогон коллекции (Collection Runner)
![Полный прогон коллекции](screenshots/полный_прогон.jpg)

[![Bug Report](https://shields.io)](bug-report.md)

#### Пример успешного запроса с проверками (200 OK)
![Пример PUT 200 OK](screenshots/put_200OK.jpg)

---

## 🔍 Покрытие тестами (структура коллекции)

* **`Character (E2E-сценарий)`** - динамическая генерация пользователя (`Pre-request Script`), регистрация (`201`), авторизация (`200`) с сохранением токена в переменную и полный CRUD-цикл (`POST` → `GET` → `PUT` → `PATCH` → `DELETE` → проверка `404`).
* **`Gods`** - проверка CRUD-операций для сущностей категории `gods`.
* **`Filtering and Sorting`** - комбинаторная проверка параметров `category` (`all`, `heroes`, `gods`, `creatures`, без параметра) и `sort` (`asc`, `desc`, без параметра) с валидацией алфавитной сортировки и фильтрации.
* **`Authorization & Negative`** - проверка негативных сценариев: дубликат логина и невалидные данные (`400`), доступ без токена или с неверным паролем (`401`), попытка изменить системные записи (`403`), несуществующий ID (`404`), неподдерживаемый метод (`405`).
* **`Дополнительно (CSV)`** - параметризованное наполнение БД тестовыми персонажами (`11` записей) из файла `character_for_test_sort.csv`.

---

## 🚀 Как запустить тесты у себя (Инструкция)

1. **Скачайте файлы:** нажмите зелёную кнопку **`<> Code`** вверху страницы → **`Download ZIP`** и распакуйте архив.
2. **Импортируйте в Postman:** откройте десктопный Postman → **`Import`** → загрузите `Olympus.postman_collection.json` и `Env_Anast_test.postman_environment.json`. В правом верхнем углу выберите окружение **`Env_Anast_test`**.
3. **Этап 1 - Наполнение БД (CSV):**
   * Откройте **Collection Runner** → оставьте галочку **только** на папке `Дополнительно` (запрос создания персонажей из CSV).
   * Нажмите **Select File** → выберите `character_for_test_sort.csv` (`Iterations: 11`) → **Run Olympus**.
4. **Этап 2 - Полный прогон коллекции:**
   * В Runner нажмите **New Run**, отметьте все основные папки и **снимите галочку с папки `Дополнительно`**.
   * Убедитесь, что файл данных не выбран (`Iterations: 1`) → нажмите **Run Olympus**.
