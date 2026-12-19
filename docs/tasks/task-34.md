# ЗАДАЧА 34

## КЛАСС MAIN

Создать в корневом пакете `ru.aston.team.one.sortingapp` класс `Main`, который выполняет роль Composition Root: создает все зависимости, собирает их в мапы, передает в `Service` и запускает приложение. Бизнес-логики в классе быть не должно.

### 1. Создание инфраструктуры

Создать экземпляры следующих классов:
- `ConsoleInput`
- `ConsolePrinter`
- `StudentInput` (передать в конструктор `ConsoleInput`)
- `Repository`
- `Saver` (использовать `JsonSaver`)
- `OccurrenceCounter`

### 2. Сборка мапы провайдеров

Создать `Map<SourceType, Provider>` и заполнить её:
- `SourceType.MANUAL` → `new ConsoleProvider(consoleInput, studentInput)`
- `SourceType.RANDOM` → `new GeneratedProvider()`
- `SourceType.FILE` → `new FileProvider()`

### 3. Сборка мапы сортировок

Создать `Map<Field, Sort>` и заполнить её:
- `Field.GROUP_NUMBER` → `new GroupNumberSort()`
- `Field.AVERAGE_SCORE` → `new AverageScoreSort()`
- `Field.RECORD_BOOK_NUMBER` → `new RecordBookNumberSort()`
- `Field.EVEN_RECORD_BOOK_NUMBER` → `new EvenRecordBookNumberSort()`

### 4. Создание Service

Передать в конструктор `Service` все созданные зависимости:
- `repository`
- `providers` (мапа)
- `sorts` (мапа)
- `consolePrinter`
- `occurrenceCounter`
- `studentInput`
- `saver`

### 5. Запуск приложения

Создать `Menu menu = new Menu(consoleInput, service);`  
Вызвать `menu.start();`