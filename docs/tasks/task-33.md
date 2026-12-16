# ЗАДАЧА 33

## КЛАСС SERVICE

Создать в пакете `service` класс `Service`, который выступает оркестратором: он не содержит бизнес-логики, ничего не возвращает и только делегирует вызовы модулям. Для выбора стратегий (провайдеров и сортировок) используется паттерн «Стратегия» через `Map`.

### 1. Поля и конструктор

Все поля `private final`. Конструктор принимает зависимости, каждое поле проверяется на `null` через `Objects.requireNonNull`.
```java
private final Repository repository;
private final Map<SourceType, Provider> providers;
private final Map<Field, Sort> sorts;
private final ConsolePrinter consolePrinter;
private final OccurrenceCounter occurrenceCounter;
private final StudentInput studentInput;
private final Saver saver;
```

### 2. Методы (все `void`)

**`inputCollection(SourceType sourceType)`**  
Получить `Provider` из мапы `providers` по ключу.  
Если `null` — `throw new IllegalArgumentException("Неизвестный источник: " + sourceType)`.  
Вызвать `provider.provide()`, результат передать в `repository.addAll(...)`.

**`printCollection()`**  
Вызвать `consolePrinter.printCollection(repository.getCollection())`.

**`sortCollection(Field field)`**  
Получить `Sort` из мапы `sorts` по ключу.  
Если `null` — `throw new IllegalArgumentException("Неизвестное поле: " + field)`.  
Вызвать `sort.sort(repository.getCollection())`, результат передать в `repository.setCollection(...)`.

**`saveToFile()`**  
Вызвать `saver.save(repository.getCollection())`.

**`countOccurrences()`**  
Получить целевого студента: `Student target = studentInput.readStudent()`.  
Вызвать `int count = occurrenceCounter.count(repository.getCollection(), target)`.  
Передать результат в `consolePrinter.printOccurrences(count)`.