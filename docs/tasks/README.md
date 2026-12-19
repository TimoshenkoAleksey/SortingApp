# Задачи проекта SortingApp

> **Навигация:** [Главная](../../README.md) · [Архитектура](../architecture.md) · [Процесс команды](../team-process.md)
> 
В этом разделе собраны технические задания (ТЗ) на все **34 задачи** проекта.  
Каждая задача оформлена отдельным файлом в формате Markdown.

## Оглавление

| № | Задача | Пакет / класс | Исполнитель | Статус |
|---|--------|---------------|-------------|--------|
| [01](task-01.md) | Класс `Student` | `model` / `Student` | Данила | Выполнено |
| [02](task-02.md) | Класс `CustomList` | `collection` / `CustomList` | Алексей | Выполнено |
| [03](task-03.md) | Класс `Menu` | `menu` / `Menu` | Данила | Выполнено |
| [04](task-04.md) | Пакет `comparator` (3 класса) | `comparator` | Роман | Выполнено |
| [05](task-05.md) | Enum `Field`, `SourceType` | `enums` | Данила | Выполнено |
| [06](task-06.md) | Класс `Repository` | `repository` | Роман | Выполнено |
| [07](task-07.md) | Интерфейсы `Provider`, `Sort` | `provider`, `sort` | Данила | Выполнено |
| [08](task-08.md) | Класс `FileProvider` | `provider` / `FileProvider` | Данила | Выполнено |
| [09](task-09.md) | Файл `students.json` | `resources` | Данила | Выполнено |
| [10](task-10.md) | Класс `AverageScoreSort` | `sort` / `AverageScoreSort` | Данила | Выполнено |
| [11](task-11.md) | Класс `RecordBookNumberSort` | `sort` / `RecordBookNumberSort` | Александр | Выполнено |
| [12](task-12.md) | Класс `GroupNumberSort` | `sort` / `GroupNumberSort` | Роман | Выполнено |
| [13](task-13.md) | Класс `Service` (скелет) | `service` / `Service` | Данила | Выполнено |
| [14](task-14.md) | Класс `JsonSaver` | `saver` / `JsonSaver` | Алексей | Выполнено |
| [15](task-15.md) | Класс `ConsoleInput` | `input` / `ConsoleInput` | Алексей | Выполнено |
| [16](task-16.md) | Класс `EvenRecordBookNumberSort` | `sort` / `EvenRecordBookNumberSort` | Аскер | Выполнено |
| [17](task-17.md) | Класс `ConsoleProvider` | `provider` / `ConsoleProvider` | Алексей | Выполнено |
| [18](task-18.md) | Класс `GeneratedProvider` | `provider` / `GeneratedProvider` | Аскер | Выполнено |
| [19](task-19.md) | Рефакторинг `FileProvider` | `provider` / `FileProvider` | Аскер | Выполнено |
| [20](task-20.md) | Рефакторинг `ConsoleInput` | `input` / `ConsoleInput` | Алексей | Выполнено |
| [21](task-21.md) | Рефакторинг `CustomList` (конструкторы) | `collection` / `CustomList` | Алексей | Выполнено |
| [22](task-22.md) | Класс `ConsolePrinter` | `printer` / `ConsolePrinter` | Аскер | Выполнено |
| [23](task-23.md) | Класс `OccurrenceCounter` | `counter` / `OccurrenceCounter` | Алексей | Выполнено |
| [24](task-24.md) | Класс `StudentInput` | `input` / `StudentInput` | Данила | Выполнено |
| [25](task-25.md) | Тесты `StudentTest` | `model` (test) | Данила | Выполнено |
| [26](task-26.md) | Тесты `CustomListTest` | `collection` (test) | Роман | Выполнено |
| [27](task-27.md) | Тесты `OccurrenceCounterTest` | `counter` (test) | Аскер | Выполнено |
| [28](task-28.md) | Тесты `ConsolePrinterTest` | `printer` (test) | Аскер | Выполнено |
| [29](task-29.md) | Тесты `StudentInputTest` | `input` (test) | Аскер | Выполнено |
| [30](task-30.md) | Тесты `RepositoryTest` | `repository` (test) | Роман | Выполнено |
| [31](task-31.md) | Тесты сортировок `SortTest` | `sort` (test) | Данила | Выполнено |
| [32](task-32.md) | Тесты `EvenRecordBookNumberSortTest` | `sort` (test) | Аскер | Выполнено |
| [33](task-33.md) | Класс `Service` (реализация) | `service` / `Service` | Данила | Выполнено |
| [34](task-34.md) | Класс `Main` | корневой пакет | Аскер | Выполнено |

## Как устроены задачи

- Каждый файл содержит описание требований, сигнатуры методов и критерии приёмки.
- Задачи пронумерованы в порядке, соответствующем этапам разработки: от модели и коллекции до сервиса и точки входа.
- Некоторые задачи являются рефакторингом предыдущих (задачи 19, 20, 21) — это отражено в названиях.

## Процесс работы

Подробнее о том, как команда брала задачи, проводила ревью и работала с канбан-доской, — в [team-process.md](../team-process.md).