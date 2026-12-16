# ЗАДАЧА 6

## ПАКЕТ REPOSITORY

### КЛАСС REPOSITORY

Создать класс `Repository`. Он будет хранить данные и работать с ними: наполнять коллекцию, предоставлять коллекцию.

Должно быть поле `CustomList<Student>`. Допустимо, пока не готов `CustomList`, объявить поле `List<Student>`.

Необходимо создать методы:
- `CustomList<Student> getCollection()`
- `setCollection(CustomList)`
- `addAll(CustomList)`

`getCollection` должен возвращать изменяемую копию.

`setCollectiom(CustomList)` должен переприсваивать полю новое значение - переданную коллекцию.

`addAll(CustomList)` - должна в стриме, по одному добавить все элементы переданного `List`.