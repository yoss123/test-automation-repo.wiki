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