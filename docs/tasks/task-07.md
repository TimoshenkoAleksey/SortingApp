# ЗАДАЧА 7

## ПАКЕТ PROVIDER
### ИНТЕРФЕЙС PROVIDER

## ПАКЕТ SORT
### ИНТЕРФЕЙС SORT

Необходимо создать два пакета и два интерфейса:

```java
package provider
interface Provider
method: List<> provide()

package sort
interface Sort
method: CustomList sort(CustomList list)
```

Метод `provide()` должен возвращать `List<Student>`.

**Пояснение.** В дальнейшем, каждый их класс будет отдельной задачей. 
Однако, лучше отдельно объявить пакеты и интерфейсы, 
чтобы избежать конфликтов версий нашего кода.