# Sprint_6

UI-автотесты для "Яндекс Самокат".

Что проверяется:
- выпадающий список в разделе "Вопросы о важном"
- создание заказа самоката
- переход по логотипу Самоката
- переход по логотипу Яндекса

Структура проекта:
- page_objects - Page Object классы
- test - тесты
- data.py - тестовые данные
- urls.py - адреса страниц
- conftest.py - фикстура браузера Firefox

Запуск тестов:
powershell
pytest -v

Запуск тестов с Allure:
powershell
pytest --alluredir=allure_results
allure serve allure_results
