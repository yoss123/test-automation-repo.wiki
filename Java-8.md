# Example 1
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