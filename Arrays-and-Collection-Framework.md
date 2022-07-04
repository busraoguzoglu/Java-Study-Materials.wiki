# Arrays and Collection Framework

## 1. Arrays:

### Declaration:

```java
type arrName[];
OR
type[] arrName;
```

### Instantiation:

```java
arrName = new type[size];
```

Can be combined in one statement:

```java
type[] myArray = new type[size];
```

If elements are already known, declaration/instantiation can be done in the following way:

```java
int[] nums = {1, 2, 1, 1, 3};
``` 
### Accessing and Editing Elements:

```java
String[] cities = {"Eskisehir", "Istanbul", "Izmir"};
System.out.println(cities[0]);

cities[0] = "Ankara";
```

## 2. Multidimensional Arrays:

### Declaration and Instantiation:

Similar to a 1D array but adding more dimensions:

### Syntax:

```java
data_type[1st dimension][2nd dimension][]..[Nth dimension] 
array_name = new data_type[size1][size2]….[sizeN];
```

As an example:

```java
int[][] intArray = new int[10][20]; //a 2D array or matrix
int[][][] intArray = new int[10][20][10]; //a 3D array
```

## 3. ArrayList:

ArrayLists are dynamic, unlike arrays. This makes them easier to use when there will be lots of manipulations to the array (adding and deleting many elements)

```java
ArrayList<Type> arrName = new ArrayList<Type>();
```

## 4. LinkedList:

```java
LinkedList<Type> linkedListName = new LinkedList<Type>();
```

## 5. Stack and Queue:

## 6. Set (HashSet):

## 7. Map (HashMap):