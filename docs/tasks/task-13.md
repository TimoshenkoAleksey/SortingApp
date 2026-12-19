# ЗАДАЧА 13

## КЛАСС SERVICE

Создать класс `Service` в пакете `service`.

Этот класс будет связующим звеном между пользовательским интерфейсом (Меню), репозиторием и сортировкой, получением первоначальных данных, а также, сохранением в файл.

На данном этапе необходимо только объявить класс и создать «скелет» методов (без реализации, заглушки). Имена методов и их предполагаемые параметры должны быть следующими:

```java
public void inputCollection(SourceType sourceType)
public void printCollection()
public void sortCollection(Field field)
public void saveToFile()
public long countOccurrences()
```