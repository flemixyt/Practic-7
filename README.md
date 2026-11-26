---
Title: "Практическая работа №7: Основные типы данных и безопасность типов в Dart"
Discipline: "Разработка мобильных приложений"
Status: "Active"
Author: "УПМ 2"
Tags: [dart, flutter, data-types, sound-null-safety, collections, records, pattern-matching]
---

# 📋 ПРАКТИЧЕСКАЯ РАБОТА №7 @flemixyt: "Основные типы данных в языке Dart (Flutter Foundation)"

> [!NOTE]
> **Цель работы:** Освоить систему типов языка Dart в контексте кроссплатформенной разработки на Flutter. Изучить числа (`int`, `double`, `num`), строки (`String`), логический тип (`bool`), базовые коллекции (`List`, `Set`, `Map`), механизм  безопасности null (Null Safety), а также современные возможности Dart 3+ (Records, Pattern Matching, Collection if/for).

---

## 📋 Содержание

1. [Архитектура системы типов Dart и Null Safety](#1-архитектура-системы-типов-dart-и-null-safety)
2. [Тема 1. Числовые типы: int, double, num и математические операции](#тема-1-числовые-типы-int-double-num-и-математические-операции)
3. [Тема 2. Строки (String), интерполяция и кодовые точки (Runes)](#тема-2-строки-string-интерполяция-и-кодовые-точки-runes)
4. [Тема 3. Логический тип (bool) и строгость условий](#тема-3-логический-тип-bool-и-строгость-условий)
5. [Тема 4. Списки (List): списковые включения и spread-операторы](#тема-4-списки-list-списковые-включения-и-spread-операторы)
6. [Тема 5. Множества (Set) и Словари (Map): парсинг JSON-структур](#тема-5-множества-set-и-словари-map-парсинг-json-структур)
7. [Тема 6. Null, Records (кортежи) и Pattern Matching](#тема-6-null-safety-records-кортежи-и-pattern-matching)
8. [50 Смешанных заданий по обработке данных (Flutter Logic Focus)](#50-смешанных-заданий-по-обработке-данных)

---

## 50 Смешанных заданий по обработке данных

### Блок 1: Числа, финансы и расчеты корзины (1–10)

1. ### Калькулятор скидки с промокодом:** Рассчитайте итоговую стоимость заказа при условии: скидка 15%, но не более 500 рублей. 
<img width="1196" height="181" alt="image" src="https://github.com/user-attachments/assets/96c0045a-1fd2-4f25-a028-1811a5fe385a" />

2. ### Форматирование цены по стандарту валют:** Преобразуйте число `15400900.5` в строку `"15 400 900.50 ₽"`. 
<img width="1193" height="267" alt="image" src="https://github.com/user-attachments/assets/33d3c463-2658-42db-bbee-e93c204a1727" />

3. ### Расчет кешбэка баллами:** Начислите 1 балл за каждые полные 100 рублей чека, используя оператор целочисленного деления `~/`. 
<img width="1192" height="161" alt="image" src="https://github.com/user-attachments/assets/3d8beba9-19d0-47ac-bdd6-196a433112e1" />

4. ### Ограничитель диапазона (Clamp):** Напишите функцию, ограничивающую уровень громкости динамика в диапазоне от `0.0` до `1.0`. 
<img width="1193" height="175" alt="image" src="https://github.com/user-attachments/assets/5fd78fad-d31c-414a-a5e8-ed5a37bfd558" />

5. ### Конвертер байтов в мегабайты:** Преобразуйте размер файла из байтов в МБ с округлением до одного знака после запятой. 
<img width="1193" height="152" alt="image" src="https://github.com/user-attachments/assets/40858188-8ee3-4d91-ae56-b9b9a408da20" />

6. ### Вычисление процентного прогресса:** По текущему шагу `current` и общему числу шагов `total` верните `double` от `0.0` до `1.0`. 
<img width="1192" height="195" alt="image" src="https://github.com/user-attachments/assets/6d6904bd-f595-4954-afb7-7b44d8bfb2d5" />

7. ### Округление до ближайшего десятка:** Округлите переданное число вверх до ближайшего числа, кратного 10 (например, `43` -> `50`). 
<img width="1198" height="166" alt="image" src="https://github.com/user-attachments/assets/7dba0936-e6cc-4a7b-ae53-343292fd6f5b" />

8. ### Калькулятор стоимости доставки:** Базовая ставка 200 руб. + 30 руб. за каждый километр свыше 5 км. 
<img width="1191" height="228" alt="image" src="https://github.com/user-attachments/assets/a849fdd7-e986-4cb1-b6a7-1004006f7405" />

9. ###  Проверка делимости без остатка:** Определите, делится ли размер скачиваемого пакета ровно на блоки по 1024 байта. 
<img width="1191" height="139" alt="image" src="https://github.com/user-attachments/assets/81684d0c-f56e-4bf9-898b-61659935a62c" />

10. ### Парсер диапазона цен:** Извлеките минимальную и максимальную цену из строки `"1500 - 4500 руб"`. 
<img width="642" height="338" alt="image" src="https://github.com/user-attachments/assets/3d2d005d-9219-4fc4-98f6-4a13fa3fcece" />

### Блок 2: Строки, валидация полей и парсинг текста (11–20)

11. ### Валидатор пароля на регулярных выражениях:** Проверьте пароль на наличие минимум 8 символов, одной цифры и одной заглавной буквы. 
<img width="1196" height="191" alt="image" src="https://github.com/user-attachments/assets/bbb94319-17ad-4c5e-8d69-1634d2d2ddfb" />

12. ### Очистка поискового ввода:** Удалите из поискового запроса двойные пробелы, спецсимволы `#`, `$`, `%` и приведите к нижнему регистру. 
<img width="1191" height="217" alt="image" src="https://github.com/user-attachments/assets/2ef86655-38c7-4bcd-ad63-ef08868ec0d0" />

13. ### Генератор сокращенного имени автора:** Преобразуйте `"Иванов Иван Иванович"` в `"Иванов И. И."`. 
<img width="1190" height="218" alt="image" src="https://github.com/user-attachments/assets/0130dcb0-4550-4765-ab94-d8ccd8a24ec3" />

14. ### Парсинг HEX-цвета для Flutter:** Преобразуйте строку вида `"#FF5722"` в целочисленное значение цвета `int` (`0xFFFF5722`). 
<img width="1191" height="192" alt="image" src="https://github.com/user-attachments/assets/49af752c-377f-4572-ae05-0ca194528dbb" />

15. ### Форматирование таймера звонка:** Переведите количество секунд `int seconds = 125` в строку вида `"02:05"`. 
<img width="1192" height="177" alt="image" src="https://github.com/user-attachments/assets/a05ad4ff-5176-4bfa-ab3e-297673dd74c3" />

16. ### Скрытие номера телефона:** Преобразуйте `"+79991234567"` в `"+7 (999) ***-**-67"`. 
<img width="1193" height="235" alt="image" src="https://github.com/user-attachments/assets/28e18a75-1108-402c-85a7-319153d10522" />

17. ### Определитель языка текста (Кириллица/Латиница):** Определите, содержит ли строка символы русского алфавита с помощью проверки диапазонов кодовых точек. 
<img width="1185" height="166" alt="image" src="https://github.com/user-attachments/assets/cc772706-c349-4a3a-ad47-87f57c79f0c3" />

18. ### Генератор слага (Slugify):** Преобразуйте заголовок статьи `"Быстрый старт во Flutter!"` в `"bystryi-start-vo-flutter"`. 
<img width="1193" height="471" alt="image" src="https://github.com/user-attachments/assets/632bda39-2cd3-490e-86e5-1a1abb74044b" />

19. ### Подсчет слов в заметке:** Подсчитайте количество слов в тексте заметки, разделенных пробелами и переносами строк. 
<img width="1193" height="235" alt="image" src="https://github.com/user-attachments/assets/7f9611a4-c662-4f09-8d97-44cb61122e32" />

20. ### Выделение тегов из текста:** Извлеките все хештеги из сообщения блога (слова, начинающиеся с `#`). 
<img width="1194" height="268" alt="image" src="https://github.com/user-attachments/assets/007dc93c-ffe2-49c7-ba9e-cb7110e7a509" />

### Блок 3: Списки, пагинация и фильтрация каталога (21–30)

21. ### Фильтр каталога по диапазону цен:** Из списка карточек товаров отберите только те, у которых цена находится в заданном диапазоне. 
<img width="1188" height="308" alt="image" src="https://github.com/user-attachments/assets/f5dddead-8663-4d45-9d6d-02af7c3be04e" />

22. ### Удаление завершенных задач из To-Do списка:** Отфильтруйте список задач, оставив только элементы со статусом `isCompleted == false`. 
<img width="1194" height="150" alt="image" src="https://github.com/user-attachments/assets/4d1e71bb-18fd-4e26-a0bc-d44ffddeb0f6" />

23. ### Инверсия порядка чатов:** Разверните список сообщений без создания промежуточных копий в памяти. 
<img width="1198" height="257" alt="image" src="https://github.com/user-attachments/assets/c5166ff3-5dfb-4a02-9287-9c7d6d850b97" />

24. ### Склейка двух списков баннеров:** Объедините системные промо-акции и персональные предложения с помощью spread-оператора `...`. 
<img width="1193" height="248" alt="image" src="https://github.com/user-attachments/assets/778078ad-3d23-48e9-9024-ccff600700e4" />

25. ### Поиск максимального элемента без библиотек:** Найдите товар с наивысшим рейтингом в списке с помощью метода `.reduce()`. 
<img width="1186" height="172" alt="image" src="https://github.com/user-attachments/assets/06823a1a-8993-45cd-aa51-008006ad475c" />

26. ### Чередование элементов списка:** Вставьте рекламный баннер после каждого 5-го элемента ленты новостей. 
<img width="1193" height="270" alt="image" src="https://github.com/user-attachments/assets/5d772d7c-bbf3-476e-887f-b8df696a5500" />

27. ### Проверка идентичности двух списков:** Напишите функцию, проверяющую, содержат ли два списка одинаковые элементы на тех же позициях. 
<img width="1197" height="218" alt="image" src="https://github.com/user-attachments/assets/1be41943-8a7c-4af0-9818-7995f09210a3" />

28. ### Извлечение уникальных категорий:** Из списка всех товаров магазина сформируйте `List<String>` уникальных названий категорий. 
<img width="1193" height="223" alt="image" src="https://github.com/user-attachments/assets/2687dc5e-43c9-4668-a39d-f06c33f04c17" />

29. ### Сортировка списка по нескольким полям:** Отсортируйте список товаров сначала по доступности на складе, а затем по возрастанию цены. 
<img width="1194" height="319" alt="image" src="https://github.com/user-attachments/assets/ef1da2da-a780-47a3-b4b0-a9cc5a040008" />

30. ### Постраничная группировка (Chunking):** Разбейте длинный список из 100 элементов на пачки (страницы) по 10 элементов. 
<img width="1199" height="242" alt="image" src="https://github.com/user-attachments/assets/0d402f81-369a-4a0f-942d-de8db817a83a" />

### Блок 4: Map, JSON-сериализация и кэширование (31–40)

31. ### Десериализация профиля:** Напишите парсер словаря `Map<String, dynamic>` в безопасные локальные переменные с дефолтными значениями. 
<img width="1190" height="233" alt="image" src="https://github.com/user-attachments/assets/a31a1967-7e22-4f5a-bf64-975f7e26c823" />

32. ### Конвертация списка в ассоциативную карту:** Преобразуйте `List<User>` в `Map<int, User>`, где ключом выступает уникальный `id`. 
<img width="1189" height="222" alt="image" src="https://github.com/user-attachments/assets/25453471-5ad2-456d-9fcd-22090fc00a03" />

33. ### Слияние локального и серверного профиля:** Объедините настройки приложения из кэша и свежие настройки с бэкенда с приоритетом сервера. 
<img width="1192" height="175" alt="image" src="https://github.com/user-attachments/assets/ba1820a0-ed7b-450e-a0ca-6cf5b694709d" />

34. ### Удаление ключей с null-значениями:** Очистите словарь от всех пар, где значение равно `null`, перед отправкой POST-запроса. 
<img width="1194" height="253" alt="image" src="https://github.com/user-attachments/assets/7cc6324c-c26d-493a-8d84-8abeba86a4f5" />

35. ### Кэш экранов (LRU-концепт):** Реализуйте простейшую карту последних 5 открытых страниц, удаляя самый старый элемент при переполнении. 
<img width="1196" height="540" alt="image" src="https://github.com/user-attachments/assets/af3c52b5-ff37-4a6c-8658-6ff61cb06c11" />

36. ### Инверсия карты (Значения становятся ключами):** Поменяйте местами ключи и значения в словаре `Map<String, String>` (гарантируя уникальность). 
<img width="632" height="294" alt="image" src="https://github.com/user-attachments/assets/9ebbb081-b5d3-4318-b5b7-ee81101789ca" />

37. ### Подсчет суммы товаров по категориям:** На основе списка покупок верните `Map<String, double>`, где ключ — категория, а значение — общая сумма затрат. 
<img width="1191" height="271" alt="image" src="https://github.com/user-attachments/assets/5e021680-897d-4d41-b30f-5c13ab5d574d" />

38. ### Валидация обязательных JSON-полей:** Проверьте, содержит ли карта ответа сервера ключи `"status"`, `"data"` и `"timestamp"`. 
<img width="1192" height="273" alt="image" src="https://github.com/user-attachments/assets/dfb34caa-716d-4a64-a73f-8583b152e07e" />

39. ### Построение дерева категорий:** Преобразуйте плоский список категорий с `parentId` в иерархическую карту подкатегорий. 
<img width="1190" height="446" alt="image" src="https://github.com/user-attachments/assets/e041e8ec-187f-4220-b09f-35dcc806369d" />

40. ### Сериализация параметров фильтра в URL:** Соберите из словаря `{"brand": "Apple", "minPrice": 50000}` строку параметров `brand=Apple&minPrice=50000`. 
<img width="577" height="238" alt="image" src="https://github.com/user-attachments/assets/117528e7-1709-4aec-9987-13e6d8a022e6" />

### Блок 5: Sound Null Safety, Records и архитектурные пайплайны (41–50)

41. ### Парсер геолокации через Record:** Напишите функцию, принимающую строку `"54.01, 38.29"` и возвращающую кортеж `(double lat, double lon)?`. 
<img width="1191" height="269" alt="image" src="https://github.com/user-attachments/assets/fbe90a81-be68-4642-94ce-b21883480be2" />

42. **Резолвер состояний загрузки (Pattern Matching):** С помощью `switch` верните текст сообщения для состояний `(isLoading: true, hasError: false)`, `(isLoading: false, hasError: true)` и `(isLoading: false, hasError: false)`. 
<img width="1194" height="206" alt="image" src="https://github.com/user-attachments/assets/d6c0c7b7-2290-464f-a5e9-927f3d7967ef" />

43. ### Безопасная цепочка вызовов (Deep Null Traversal):** Считайте улицу из вложенного объекта компании: `user?.company?.address?.street ?? "Адрес не указан"`. 
<img width="1196" height="192" alt="image" src="https://github.com/user-attachments/assets/e9394e73-e71f-4c32-9930-87fed932e338" />

44. ### Сопоставление типа ответа API:** Напишите функцию обработки ответа через сопоставление типов: `case int code`, `case String error`, `case Map data`. 
<img width="1197" height="307" alt="image" src="https://github.com/user-attachments/assets/2614b2d6-9c05-475d-a2b7-2ced14392316" />

45. ### Деструктуризация координат точки в цикле:** Пройдитесь по списку кортежей `List<(int x, int y)>` с прямой деструктуризацией `for (var (x, y) in points)`. 
<img width="1191" height="187" alt="image" src="https://github.com/user-attachments/assets/6d98fc21-a7e8-4b22-ad4a-4f2c997205ad" />

46. ### Обмен значений двух переменных без третьей:** Поменяйте местами значения переменных `a` и `b` с помощью синтаксиса кортежей: `(a, b) = (b, a)`. 
<img width="1192" height="214" alt="image" src="https://github.com/user-attachments/assets/dec13e99-9648-4cf5-9530-87c4ae39b2b7" />

47. ### Валидатор комплексной формы регистрации:** Функция возвращает Record `({bool isValid, List<String> errors})` с перечнем всех найденных ошибок формы. 
<img width="1193" height="443" alt="image" src="https://github.com/user-attachments/assets/3619d783-181e-4a55-8612-928819e309e2" />

48. ### Обработка диапазона громкости через Switch Guard:** Используйте паттерн с условием `when`: `case int v when v > 80 => "Слишком громко!"`.
<img width="1191" height="234" alt="image" src="https://github.com/user-attachments/assets/640b50d5-581a-447e-b587-98293e966ee5" />

49. ### Пайплайн очистки телефонной книги:** Дан список `List<String?>` с поврежденными записями. Очистите его от `null`, пустых строк и верните `Set<String>` уникальных нормализованных номеров. 
<img width="1195" height="266" alt="image" src="https://github.com/user-attachments/assets/5b9cff04-b198-4d06-8410-4fedc9ab8ab0" />

50. ### Итоговый аналитический модуль корзины:** 
<img width="1180" height="516" alt="image" src="https://github.com/user-attachments/assets/e10c0ddc-c7d8-4e91-adf5-44e3e4fe6561" />


    - Примите корзину покупок в виде `List<Map<String, dynamic>>`.
    - Рассчитайте общую стоимость позиций с учетом индивидуальных скидок.
    - Выделите категории товаров и проверьте бесплатность доставки (от 2000 руб.).
    - Верните результат в виде именованного кортежа `({double total, double discountAmount, bool isFreeDelivery})`.
---
