The next examples are taken from the great course of [Learn Java Functional Programming with Lambdas & Streams](https://www.udemy.com/course/functional-programming-with-java/) in Udemy 

### Example for filter, map & method reference
```java
public class FP01Structured {

    public static void main(String[] args) {

        List<Integer> listOfNumbers = List.of(1,2,3,4,5,6,7,8,9,10);
        printOddNumbersFromTheList(listOfNumbers);
    }

    private static void printOddNumbersFromTheList(List<Integer> listOfNumbers) {
        listOfNumbers.stream()
                .filter(number -> number%2 != 0) // Lamdba expression usage (->) ; Filter values to use them in the forEach()
                .map(number -> "Square of "+number+" is " + (number * number)) // Use map to hold values to be used in the forEach()
                .forEach(System.out::println); // Method reference usage (::)
    }
}
```

### Example for reduce, distinct, sort with comparators and creating lists using collectors
```java
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

public class FP02Structured {

    public static void main(String[] args) {
        List<Integer> listOfIntegers = List.of(12,3,16,14,6,2,29,3,2);

        // Example 1: The 3 next line will result the same
        System.out.println("Sum of integers in array: "+listOfIntegers.stream().reduce(0, FP02Structured::sum));
        System.out.println("Sum of integers in array: "+listOfIntegers.stream().reduce(0, (x,y) -> (x+y)));
        System.out.println("Sum of integers in array: "+listOfIntegers.stream().reduce(0, Integer::sum));

        // Example 2
        System.out.println("\nThe biggest number in the list of integers: "+listOfIntegers.stream().reduce(Integer.MIN_VALUE, (x,y) -> x>y?x:y));

        // Example 3: The 2 next line will result the same
        System.out.println("\nSum of square of the integers in the list: "+listOfIntegers.stream().reduce(0, (x,y) -> x + y*y));
        System.out.println("Sum of square of the integers in the list: "+listOfIntegers.stream().map(x -> x*x).reduce(0, Integer::sum));

        // Example 4
        System.out.println("\nSum of Odd integers in the list: "+listOfIntegers.stream().filter(x -> x%2 > 0).reduce(0, Integer::sum));

        // Example 5
        System.out.println("\nThe distinct integers in the list: ");
        listOfIntegers.stream().distinct().forEach(System.out::println);

        // Example 6
        System.out.println("\nSorted integers in the list: ");
        listOfIntegers.stream().sorted().forEach(System.out::println);

        // Example 7
        System.out.println("\nSorted distinct integers in the list: ");
        listOfIntegers.stream().distinct().sorted().forEach(System.out::println);

        // Example 8
        System.out.println("\nSorted strings in a list: ");
        List.of("Rami","Beni","Avi","Sahar","Barchuk","Yossi","Nahum").stream().sorted().forEach(System.out::println);

        // Example 9
        System.out.println("\nSorted strings in a list in desc order: ");
        List.of("Rami","Beni","Avi","Sahar","Barchuk","Yossi","Nahum").stream().sorted(Comparator.reverseOrder()).forEach(System.out::println);

        // Example 10
        System.out.println("\nSorted strings in a list by their length: ");
        List.of("Rami","Beni","Avi","Sahar","Barchuk","Yossi","Nahum").stream().sorted(Comparator.comparing(x -> x.length())).forEach(System.out::println);

        // Example 11
        System.out.println("\nCreate a list of square numbers in the list: "
                +List.of(14,3,2,14,21,34,45,22,65,55,32,100).stream().map(x -> x*x).collect(Collectors.toList()));

        // Example 12
        System.out.println("\nCreate a list of Odd numbers in the list: "
                +List.of(14,3,2,14,21,34,45,22,65,55,32,100).stream().filter(x -> x%2==1).collect(Collectors.toList()));

        // Example 13
        System.out.println("\nCreate a list of the lengths of the strings: "
                +List.of("Rami","Beni","Avi","Sahar","Barchuk","Yossi","Nahum").stream().map(x -> x.length()).collect(Collectors.toList()));
    }

    private static int sum(int a, int b) {
        return a + b;
    }
}
```

### Examples of Functional interfaces: Predicate, Function & Consumer
```java
import java.util.List;
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;

public class FP04Structured {

    public static void main(String[] args) {
        List<Integer> numbers = List.of(1,2,3,4,5,6,7,8,9,10,11,12);

//        numbers.stream()
//                .filter(x -> x%2==0)
//                .map(x -> x*x)
//                .forEach(System.out::println);

        /**
         * Predicate is a boolean-valued function of one argument.
         * It's a functional interface whose functional method is test(Object).
         * Since version 1.8
         * <T> – the type of the input to the predicate
         */
        Predicate<Integer> isEvenPredicate = new Predicate<Integer>() {
            @Override
            public boolean test(Integer x) {
                return x%2==0;
            }
        };

        /**
         * Function<T,R> represents a function that accepts one argument and produces a result.
         * This is a functional interface whose functional method is apply(Object).
         * Since version 1.8
         * Type parameters:
         * <T> – the type of the input to the function
         * <R> – the type of the result of the function
         */
        Function<Integer, Integer> squareFunction = new Function<Integer, Integer>() {
            @Override
            public Integer apply(Integer x) {
                return x*x;
            }
        };

        /**
         * Represents an operation that accepts a single input argument and returns no result.
         * Unlike most other functional interfaces, Consumer is expected to operate via side-effects.
         * This is a functional interface whose functional method is accept(Object).
         * Since version 1.8
         * Type parameters:
         * <T> – the type of the input to the operation
         */
        Consumer<Integer> sysoutConsumer = new Consumer<Integer>() {
            @Override
            public void accept(Integer x) {
                System.out.println(x);
            }
        };

        numbers.stream()
                .filter(isEvenPredicate)
                .map(squareFunction)
                .forEach(sysoutConsumer);
    }
}

```

### Examples of BinaryOperator
```java
import java.util.List;
import java.util.function.BinaryOperator;

public class FP04_2Structured {

    public static void main(String[] args) {
        List<Integer> numbers = List.of(1,2,3,4,5,6,7,8,9,10,11,12);

//        System.out.println(numbers.stream().reduce(0, Integer::sum));

        /**
         * Represents an operation upon two operands of the same type, producing a result of the same type as the operands.
         * This is a specialization of BiFunction for the case where the operands and the result are all of the same type.
         * This is a functional interface whose functional method is apply(Object, Object).
         * Since version 1.8
         * See Also: BiFunction, UnaryOperator
         * Type parameters:
         * <T> – the type of the operands and result of the operator
         */
        BinaryOperator<Integer> binaryOperator = new BinaryOperator<Integer>() {
            @Override
            public Integer apply(Integer a, Integer b) {
                return a + b;
            }
        };

        System.out.println(numbers.stream().reduce(0, binaryOperator));

    }
}
```

### Examples of Behavior parameterization with Functional programming
```java
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class FP04_3Structured {

    public static void main(String[] args) {
        List<Integer> numbers = List.of(1,2,3,4,5,6,7,8,9,10,11,12);

        // 1st example
        System.out.println("Next are the even numbers in the list:");
        filterAndPrint(numbers, x -> x%2==0);
        System.out.println("Next are the odd numbers in the list:");
        filterAndPrint(numbers, x -> x%2!=0);
        System.out.println("Next are the numbers multiple by 3 in the list:");
        filterAndPrint(numbers, x -> x%3==0);

        // 2nd example
        System.out.println(getCollect(numbers, x -> x * x));
        System.out.println(getCollect(numbers, x -> x * x * x));
        System.out.println(getCollect(numbers, x -> x + x));

    }

    private static List<Integer> getCollect(List<Integer> numbers, Function<Integer, Integer> mappingFunction) {
        return numbers.stream().map(mappingFunction).collect(Collectors.toList());
    }

    private static void filterAndPrint(List<Integer> numbers, Predicate<Integer> predicate) {
        numbers.stream().filter(predicate).forEach(System.out::println);
    }
}
```

### Examples of Supplier and UnaryOperator
```java
import java.util.Random;
import java.util.function.Supplier;
import java.util.function.UnaryOperator;

public class FP04_5Structured {

    public static void main(String[] args) {

        /**
         * Supplier acts like a Factory design pattern.
         * Represents a supplier of results.
         * There is no requirement that a new or distinct result be returned each time the supplier is invoked.
         * This is a functional interface whose functional method is get().
         * Since version 1.8
         * Type parameters:
         * <T> – the type of results supplied by this supplier
         */
        Supplier<Integer> randomIntegerSupplier = () -> {
          Random random = new Random();
          return random.nextInt(1000);
        };
        System.out.println(randomIntegerSupplier.get());

        /**
         * Represents an operation on a single operand that produces a result of the same type as its operand. This is a specialization of Function for the case where the operand and result are of the same type.
         * This is a functional interface whose functional method is apply(Object).
         * Since version 1.8
         * See Also:
         * Function
         * Type parameters:
         * <T> – the type of the operand and result of the operator
         */
        UnaryOperator<Integer> unaryOperator = x -> 3 * x;
        System.out.println(unaryOperator.apply(10));
    }
}
```

### Examples of BiPredicate, BiFunction, BiConsumer and primitive functional
```java
import java.util.function.*;

public class FP04_6Structured {

    public static void main(String[] args) {

        /**
         * Acts like Predicate but accepting 2 parameters (returns boolean value)
         * This is a functional interface whose functional method is test(Object, Object).
         * Since version 1.8
         * Type parameters:
         * <T> – the type of the first argument to the predicate
         * <U> – the type of the second argument the predicate
         */
        BiPredicate<Integer, String> biPredicate = (number, str) -> {
            return number<10 && str.length()>3;
        };
        System.out.println(biPredicate.test(5, "yoss")); // prints 'true'

        /**
         * Acts like Function but accept 2 parameters instead of 1.
         * This is a functional interface whose functional method is apply(Object, Object).
         * Since version 1.8
         * Type parameters:
         * <T> – the type of the first argument to the function
         * <U> – the type of the second argument to the function
         * <R> – the type of the result of the function
         */
        BiFunction<Integer, String, String> biFunction = (number, str) -> {
            return number + " " + str;
        };
        System.out.println(biFunction.apply(55555, "yoss")); // prints '55555 yoss'

        BiConsumer<Integer, String> biConsumer = (number, str) -> {
            System.out.println(number);
            System.out.println(str);
        };
        biConsumer.accept(55555, "yossi"); // prints '55555 yossi'

        // It's better to use primitives than Objects as its consumes much less time
        // So we can use int instead of Integer when we want to use the next functions:
        // IntBinaryOperator
        // IntConsumer
        // IntFunction
        // IntPredicate
        // IntSupplier
        // IntToDoubleFunction
        // IntToLongFunction
        // IntUnaryOperator
        // For example:
        IntBinaryOperator intBinaryOperator = (x,y) -> x + y;
        System.out.println(intBinaryOperator.applyAsInt(5,7));
    }
}
```

### Examples of Method references
```java
import java.util.List;

public class FP04_8Structured {

    private static void printTheCities(String city) {
        System.out.println(city);
    }

    public static void main(String[] args) {

        List<String> cities = List.of("Tlv", "Ramat-Gan", "Hadera", "Holon", "Bat-Yam");

        //Instead of the next calls
        cities.stream()
                .map(city -> city.toUpperCase())
                .forEach(System.out::println);

        // We can use method reference as
        cities.stream()
                .map(String::toUpperCase)
                .forEach(FP04_8Structured::printTheCities);
    }
}
```