# Архитектура проекта SortingApp

> **Навигация:** [Главная](../README.md) · [Задачи](tasks/README.md) · [Процесс команды](team-process.md)

## Схема

![Схема архитектуры SortingApp](images/architecture-scheme.png)

## Обзор

Проект построен по принципам **слоистой архитектуры (Layered Architecture)** с внедрением зависимостей (DI). Направление зависимостей — строго сверху вниз: от точки входа к хранилищу. Классы не знают о слоях, расположенных выше них.

```
Main → Menu → Service → Repository
              ↓
   Provider, Sort, Counter, Saver, Printer
```

## Слои и ответственность

### Точка входа (`Main`)
- **Composition Root**: создаёт все зависимости, собирает мапы провайдеров и сортировок, передаёт их в `Service` и запускает `Menu`.
- Не содержит бизнес-логики.

### Пользовательский интерфейс (`menu`, `printer`, `input`)
- `Menu` — отвечает только за взаимодействие с пользователем: отображение меню, чтение выбора и делегирование вызовов `Service`. Никакой бизнес-логики.
- `ConsolePrinter` — форматированный вывод коллекции и результатов подсчёта в консоль.
- `ConsoleInput` — единая точка ввода из консоли (инкапсулирует `Scanner`, обрабатывает некорректный ввод и EOF).
- `StudentInput` — чтение данных одного студента через `ConsoleInput` с повторным вводом при ошибке валидации.

### Оркестратор (`service`)
- `Service` — связующее звено между UI, репозиторием, провайдерами, сортировками, счётчиком и сохранением.
- Не содержит бизнес-логики: только делегирует вызовы модулям.
- Для выбора стратегий использует `Map<SourceType, Provider>` и `Map<Field, Sort>`.

### Доменная модель (`model`, `enums`)
- `Student` — неизменяемый `record` с валидацией в компактном конструкторе, паттерном «Строитель» и реализацией `Comparable` (сравнение по всем трём полям, согласованное с `equals`/`hashCode`).
- `Field` — enum полей для сортировки: `GROUP_NUMBER`, `AVERAGE_SCORE`, `RECORD_BOOK_NUMBER`, `EVEN_RECORD_BOOK_NUMBER`.
- `SourceType` — enum источников данных: `MANUAL`, `RANDOM`, `FILE`.

### Хранилище (`repository`, `collection`)
- `Repository` — in-memory хранилище `CustomList<Student>`. Предоставляет `getCollection()` (возвращает изменяемую копию), `setCollection(...)`, `addAll(...)`. Не знает о `Service` и `Menu`.
- `CustomList<E> extends AbstractList<E>` — кастомная коллекция на массиве с ручным расширением, контролем размера, копирующим конструктором и конструктором по умолчанию.

### Источники данных (`provider`)
- Интерфейс `Provider` с методом `List<Student> provide()`.
- Реализации:
    - `ConsoleProvider` — ручной ввод через `ConsoleInput` и `StudentInput`.
    - `GeneratedProvider` — генерация случайных студентов (`Random`).
    - `FileProvider` — чтение из JSON (стандартный файл в `resources` или путь из файловой системы), с обработкой ошибок без падения приложения.

### Сортировка (`sort`, `comparator`)
- Интерфейс `Sort` с методом `CustomList sort(CustomList list)`.
- Реализации:
    - `GroupNumberSort` — по номеру группы.
    - `AverageScoreSort` — по среднему баллу.
    - `RecordBookNumberSort` — по номеру зачётной книжки.
    - `EvenRecordBookNumberSort` — чётные номера сортируются по возрастанию, нечётные остаются на исходных позициях.
- `comparator` — классы `GroupNumberComparator`, `AverageScoreComparator`, `RecordBookComparator` для сравнения по одному полю.

### Подсчёт вхождений (`counter`)
- `OccurrenceCounter` — многопоточный подсчёт вхождений целевого студента в коллекцию через `ExecutorService` и `AtomicInteger` с разбиением на чанки. Не выводит в консоль — только возвращает число.

### Сохранение (`saver`)
- Интерфейс `Saver` с универсальным методом `<T> void save(List<T> list)`.
- `JsonSaver` — сохранение в JSON по алгоритму **Read-Modify-Write**: чтение существующего файла, объединение с новыми данными, перезапись. Использует `ObjectMapper` (Jackson).

## Паттерны проектирования

- **Стратегия** — выбор провайдера (`Map<SourceType, Provider>`) и сортировки (`Map<Field, Sort>`) через `enum`-ключи.
- **Строитель (Builder)** — в `Student` (совместно с аннотациями Jackson для десериализации).
- **Композиция** — `Service` как оркестратор, делегирующий работу специализированным классам.
- **Внедрение зависимостей (DI)** — зависимости передаются через конструкторы (например, `ConsoleInput`, `Service`, `Menu`, `StudentInput`).
- **Composition Root** — `Main` создаёт и связывает все зависимости.

## Многопоточность

- `OccurrenceCounter` использует `ExecutorService`, `Future` и `AtomicInteger`.
- Количество потоков: `Math.min(Runtime.getRuntime().availableProcessors(), students.size())`.
- Размер чанка: `(int) Math.ceil((double) students.size() / threadCount)`.
- Разбиение через `IntStream.range(0, threadCount)`, пустые чанки отфильтровываются.
- Корректная обработка `InterruptedException` (восстановление флага прерывания) и `ExecutionException`.

## Обработка ошибок

- Валидация в `Student` выбрасывает `IllegalArgumentException`.
- `ConsoleInput` обрабатывает некорректный ввод и EOF (`IllegalStateException`).
- `FileProvider` при ошибках чтения выводит сообщение и возвращает пустой список, не роняя приложение.
- `Repository` проверяет `null` в `setCollection` и `addAll` (`IllegalArgumentException`).
- `Service` при неизвестном ключе в мапе выбрасывает `IllegalArgumentException`.

## Тестирование

- Фреймворк: **JUnit 5**.
- Покрыты: `Student`, `CustomList`, `OccurrenceCounter`, `ConsolePrinter`, `StudentInput`, `Repository`, все реализации `Sort` (включая `EvenRecordBookNumberSort`).
- Для тестов ввода используется `ByteArrayInputStream`, для перехвата вывода — `ByteArrayOutputStream` + `PrintStream` с восстановлением `System.out` в `finally`.

## Технологии

- **Java 21** (`record`, `switch`-выражения, `Streams`, `ExecutorService`).
- **Maven** — управление зависимостями и сборка.
- **Jackson** — работа с JSON.
- **JUnit 5** — модульное тестирование.