# ЗАДАЧА 24

## КЛАСС STUDENTINPUT

Создать в пакете `input` класс `StudentInput`, который отвечает за ввод данных одного студента с консоли и возвращает готовый объект `Student`. Класс не должен содержать бизнес-логики и не должен работать со списками — только чтение полей и создание одного объекта.

### 1. Поля и конструктор

Класс должен принимать `ConsoleInput` через конструктор (внедрение зависимости).
```java
private final ConsoleInput input;

public StudentInput(ConsoleInput input) {
    this.input = input; // можно использовать Objects.requireNonNull, как в Menu
}
```

### 2. Основной метод

```java
public Student readStudent()
```

**Логика работы метода (бесконечный цикл до успешного ввода):**

Запросите три поля через `input`:
```java
int groupNumber = input.readInt("Введите номер группы: ");
double averageNumber = input.readDouble("Введите средний балл: ");
int recordBookNumber = input.readInt("Введите номер зачетной книжки: ");
```

Создайте студента через `Student.Builder`.

Верните `Student`, если создание прошло успешно.

Если `Student` выбросил `IllegalArgumentException` (валидация не прошла) — выведите сообщение об ошибке и повторите ввод:
```java
catch (IllegalArgumentException e) {
    System.out.println("Ошибка: " + e.getMessage() + ". Повторите ввод.");
}
```

**Подсказка:** Логика цикла почти полностью повторяет внутренний `while` из `ConsoleProvider`. Можно скопировать этот фрагмент оттуда и адаптировать под один объект (без счетчика `addedCount` и без списка).

По сути, требуется вынести логику получения одного студента из `ConsoleProvider` в отдельный класс. Думаю, будет уместно сразу заменить код создания одного студента в `ConsoleProvider` на вызов метода `readStudent()` из `StudentInput`.