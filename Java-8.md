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

### Example for reduce
```java
import java.util.List;

public class FP02Structured {

    public static void main(String[] args) {
        List<Integer> listOfIntegers = List.of(12,3,16,14,6,2,29);

        System.out.println("The biggest number in the list of numbers: "+listOfIntegers.stream().reduce(0, FP02Structured::biggestNumber));

        // The 3 next line will result the same
        System.out.println("Sum of numbers in array: "+listOfIntegers.stream().reduce(0, FP02Structured::sum));
        System.out.println("Sum of numbers in array: "+listOfIntegers.stream().reduce(0, (x,y) -> (x+y)));
        System.out.println("Sum of numbers in array: "+listOfIntegers.stream().reduce(0, Integer::sum));
    }

    private static int sum(int a, int b) {
        return a + b;
    }

    private static int biggestNumber(int a, int b) {
        if(a>b)return a;
        else return b;
    }
}
```