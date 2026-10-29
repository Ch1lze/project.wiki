# Структурная декомпозиция проекта (WBS)

## 1. Анализ и планирование

- **1.1.** Анализ требований к системе — [[Issue #3](https://github.com/Ch1lze/project/issues/3)](https://github.com/Ch1lze/project/issues/3).
- **1.2.** Подготовка и проверка набора данных о ДТП — [[Issue #19](https://github.com/Ch1lze/project/issues/19)](https://github.com/Ch1lze/project/issues/19).
- **1.3.** Определение критериев качества и приоритетов.

## 2. Проектирование

- **2.1.** Проектирование архитектуры приложения — [[Issue #5](https://github.com/Ch1lze/project/issues/5)](https://github.com/Ch1lze/project/issues/5).
- **2.2.** Проектирование структуры пользовательского интерфейса — [[Issue #5](https://github.com/Ch1lze/project/issues/5)](https://github.com/Ch1lze/project/issues/5).
- **2.3.** Определение структуры модулей обработки данных — [[Issue #5](https://github.com/Ch1lze/project/issues/5)](https://github.com/Ch1lze/project/issues/5).

## 3. Разработка приложения

- **3.1. Загрузка данных** — [[Issue #14](https://github.com/Ch1lze/project/issues/14)](https://github.com/Ch1lze/project/issues/14).
  - **3.1.1.** Реализация загрузки CSV.
  - **3.1.2.** Реализация загрузки Excel.
  - **3.1.3.** Проверка формата и структуры файлов.

- **3.2. Табличное представление** — [[Issue #7](https://github.com/Ch1lze/project/issues/7)](https://github.com/Ch1lze/project/issues/7).
  - **3.2.1.** Отображение загруженных данных.
  - **3.2.2.** Обработка ошибок чтения данных.

- **3.3. Фильтрация** — [[Issue #8](https://github.com/Ch1lze/project/issues/8)](https://github.com/Ch1lze/project/issues/8).
  - **3.3.1.** Фильтрация по регионам.
  - **3.3.2.** Фильтрация по годам.
  - **3.3.3.** Сброс фильтров.

- **3.4. Статистический анализ** — [[Issue #9](https://github.com/Ch1lze/project/issues/9)](https://github.com/Ch1lze/project/issues/9).
  - **3.4.1.** Расчёт основных статистических показателей.
  - **3.4.2.** Обработка отсутствующих и некорректных значений.

- **3.5. Визуализация** — [[Issue #10](https://github.com/Ch1lze/project/issues/10)](https://github.com/Ch1lze/project/issues/10).
  - **3.5.1.** Построение графиков.
  - **3.5.2.** Обновление графиков после фильтрации.

## 4. Тестирование

- **4.1.** Проверка загрузки корректных CSV- и Excel-файлов — [[Issue #11](https://github.com/Ch1lze/project/issues/11)](https://github.com/Ch1lze/project/issues/11).
- **4.2.** Проверка обработки некорректных файлов — [[Issue #11](https://github.com/Ch1lze/project/issues/11)](https://github.com/Ch1lze/project/issues/11).
- **4.3.** Проверка правильности фильтрации — [[Issue #11](https://github.com/Ch1lze/project/issues/11)](https://github.com/Ch1lze/project/issues/11).
- **4.4.** Проверка расчётов статистики — [[Issue #11](https://github.com/Ch1lze/project/issues/11)](https://github.com/Ch1lze/project/issues/11).
- **4.5.** Проверка построения и обновления графиков — [[Issue #11](https://github.com/Ch1lze/project/issues/11)](https://github.com/Ch1lze/project/issues/11).

## 5. Документация и подготовка к демонстрации

- **5.1.** Подготовка README.md — [[Issue #17](https://github.com/Ch1lze/project/issues/17)](https://github.com/Ch1lze/project/issues/17).
- **5.2.** Оформление Wiki и архитектурной диаграммы — [[Issue #17](https://github.com/Ch1lze/project/issues/17)](https://github.com/Ch1lze/project/issues/17).
- **5.3.** Подготовка демонстрации приложения — [[Issue #17](https://github.com/Ch1lze/project/issues/17)](https://github.com/Ch1lze/project/issues/17).
- **5.4.** Проверка готовности проекта к сдаче — [[Issue #17](https://github.com/Ch1lze/project/issues/17)](https://github.com/Ch1lze/project/issues/17).

## 6. Приоритеты реализации по MoSCoW

- **Must have:** загрузка CSV и Excel, проверка файлов, отображение таблицы, обработка ошибок, подготовка README.md.
- **Should have:** фильтрация по регионам и годам, расчёт основных статистических показателей.
- **Could have:** дополнительные виды графиков, расширенные настройки визуализации.
- **Won't have в первой версии:** автоматическое получение данных о ДТП из внешних источников без загрузки файла.

Приоритеты используются для определения порядка реализации задач и отражаются соответствующими метками в GitHub Issues.

## 7. Проверка декомпозиции

Структура включает этапы анализа, проектирования, разработки, тестирования и подготовки документации. Основные работы сопоставлены с задачами GitHub Issues. Повторное использование одной задачи для нескольких связанных подпунктов отражает то, что эти работы объединены в рамках одной задачи бэклога.