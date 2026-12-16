# ЗАДАЧА 8

## КЛАСС FILEPROVIDER

Создать класс `FileProvider` в пакете `provider` (из задачи 7), имплементировать в нем (им) интерфейс `Provider` и реализовать метод  
`public List<Student> provide()`.

Он будет читать файл json со списком студентов.  
Для чтения из json нужно использовать `ObjectMapper` и его метод для чтения массива (json может содержать только один объект и только один массив).  
Для класса нужен только один `ObjectMapper`, сохраните его в поле класса!
```java
private final ObjectMapper mapper = new ObjectMapper();
```

Дополнительные служебные методы - по усмотрению.

Метод должен как то получать адрес json.
Пусть адрес json файла будет захардкожен в поле класса!
Сам файл будет в папке resources

```java
private static final String FILE_PATH = "students.json";
```
Пусть в этой задаче будет так!