# ЗАДАЧА 23

## КЛАСС OCCURRENCECOUNTER

Создать в пакете `counter` класс `OccurrenceCounter`, который многопоточно подсчитывает количество вхождений целевого студента в коллекцию и возвращает результат. Класс не должен ничего выводить в консоль — только считать и возвращать число.

### 1. Метод подсчета

```java
public int count(List<Student> students, Student target)
```

**Логика работы метода:**

**Валидация (fail-fast):**
```java
if (students == null) throw new IllegalArgumentException("Коллекция не может быть null");
if (target == null) throw new IllegalArgumentException("Искомый студент не может быть null");
if (students.isEmpty()) return 0;
```

**Параметры многопоточности:**

**Количество потоков:** `Math.min(Runtime.getRuntime().availableProcessors(), students.size())`.

**Размер чанка:** `(int) Math.ceil((double) students.size() / threadCount)`.

**Разбиение на чанки:** используй `IntStream.range(0, threadCount)`, вычисли `start/end` для каждого потока, отфильтруй пустые чанки через `.filter(chunk -> !chunk.isEmpty())`.

**Подсчет:** создай `AtomicInteger counter`, отправь каждый чанк в `ExecutorService` через `submit()`. Внутри задачи сравнивай через `s.equals(target)` и делай `counter.incrementAndGet()`.

**Ожидание:** пробегись по `Future`, вызывая `get()`. Обработай исключения:  
`InterruptedException` → `Thread.currentThread().interrupt()`, затем `throw new RuntimeException(..., e)`.  
`ExecutionException` → `throw new RuntimeException(..., e.getCause())`.

**Завершение пула:** `executor.shutdown()` в блоке `finally`.

**Возврат:** `counter.get()`.