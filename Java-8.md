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

***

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

***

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

***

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

***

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

***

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

***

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

***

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

***

### Examples of Matching (allMtch/noneMatch/anyMatch) ,Sorting, skip/limit/takeWhile/dropWhile, Finding (top/max/max/findFirst/findAny), sum/average/count and Grouping into Map using groupingBy
```Java
package programming;

import java.util.Comparator;
import java.util.List;
import java.util.function.Predicate;
import java.util.stream.Collectors;

class Course {
	private String name;
	private String category;
	private int reviewScore;
	private int noOfStudents;

	public Course(String name, String category, int reviewScore, int noOfStudents) {
		super();
		this.name = name;
		this.category = category;
		this.reviewScore = reviewScore;
		this.noOfStudents = noOfStudents;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public String getCategory() {
		return category;
	}

	public void setCategory(String category) {
		this.category = category;
	}

	public int getReviewScore() {
		return reviewScore;
	}

	public void setReviewScore(int reviewScore) {
		this.reviewScore = reviewScore;
	}

	public int getNoOfStudents() {
		return noOfStudents;
	}

	public void setNoOfStudents(int noOfStudents) {
		this.noOfStudents = noOfStudents;
	}

	public String toString() {
		return name + ":" + noOfStudents + ":" + reviewScore;
	}

}

public class FP04CustomClass {

	public static void main(String[] args) {
		List<Course> courses = List.of(new Course("Spring", "Framework", 98, 20000),
				new Course("Spring Boot", "Framework", 95, 18000), new Course("API", "Microservices", 97, 22000),
				new Course("Microservices", "Microservices", 96, 25000),
				new Course("FullStack", "FullStack", 91, 14000), new Course("AWS", "Cloud", 92, 21000),
				new Course("Azure", "Cloud", 99, 21000), new Course("Docker", "Cloud", 92, 20000),
				new Course("Kubernetes", "Cloud", 91, 20000));

		// allMatch, noneMatch, anyMatch
		Predicate<Course> reviewScoreGreaterThan95Predicate 
			= course -> course.getReviewScore() > 95;

		Predicate<Course> reviewScoreGreaterThan90Predicate 
			= course -> course.getReviewScore() > 90;
			
		Predicate<Course> reviewScoreLessThan90Predicate 
			= course -> course.getReviewScore() < 90;

		System.out.println(courses.stream().allMatch(reviewScoreGreaterThan95Predicate));
		
		System.out.println(courses.stream().noneMatch(reviewScoreLessThan90Predicate));
		
		System.out.println(courses.stream().anyMatch(reviewScoreLessThan90Predicate));
		
		System.out.println(courses.stream().anyMatch(reviewScoreGreaterThan95Predicate));
		
		Comparator<Course> comparingByNoOfStudentsIncreasing 
					= Comparator.comparingInt(Course::getNoOfStudents);
		
		System.out.println(
				courses.stream()
				.sorted(comparingByNoOfStudentsIncreasing)
				.collect(Collectors.toList()));
		//[FullStack:14000:91, Spring Boot:18000:95, Spring:20000:98, Docker:20000:92, Kubernetes:20000:91, AWS:21000:92, Azure:21000:99, API:22000:97, Microservices:25000:96]

		Comparator<Course> comparingByNoOfStudentsDecreasing 
					= Comparator.comparingInt(Course::getNoOfStudents).reversed();
		
		System.out.println(
				courses.stream()
				.sorted(comparingByNoOfStudentsDecreasing)
				.collect(Collectors.toList()));
		//[Microservices:25000:96, API:22000:97, AWS:21000:92, Azure:21000:99, Spring:20000:98, Docker:20000:92, Kubernetes:20000:91, Spring Boot:18000:95, FullStack:14000:91]
		
		
		Comparator<Course> comparingByNoOfStudentsAndNoOfReviews 
				= Comparator.comparingInt(Course::getNoOfStudents)
							.thenComparingInt(Course::getReviewScore)
							.reversed();

		System.out.println(
				courses.stream()
				.sorted(comparingByNoOfStudentsAndNoOfReviews)
				.collect(Collectors.toList()));
		//[Microservices:25000:96, API:22000:97, Azure:21000:99, AWS:21000:92, Spring:20000:98, Docker:20000:92, Kubernetes:20000:91, Spring Boot:18000:95, FullStack:14000:91]

		System.out.println(
				courses.stream()
				.sorted(comparingByNoOfStudentsAndNoOfReviews)
				.limit(5)
				.collect(Collectors.toList()));
		//[Microservices:25000:96, API:22000:97, Azure:21000:99, AWS:21000:92, Spring:20000:98]
		
		System.out.println(
				courses.stream()
				.sorted(comparingByNoOfStudentsAndNoOfReviews)
				.skip(3)
				.collect(Collectors.toList()));
		//[AWS:21000:92, Spring:20000:98, Docker:20000:92, Kubernetes:20000:91, Spring Boot:18000:95, FullStack:14000:91]


		System.out.println(
				courses.stream()
				.sorted(comparingByNoOfStudentsAndNoOfReviews)
				.skip(3)
				.limit(5)
				.collect(Collectors.toList()));
		//[AWS:21000:92, Spring:20000:98, Docker:20000:92, Kubernetes:20000:91, Spring Boot:18000:95]
		
		System.out.println(courses);
		
		//[Spring:20000:98, Spring Boot:18000:95, API:22000:97, Microservices:25000:96, FullStack:14000:91, AWS:21000:92, Azure:21000:99, Docker:20000:92, Kubernetes:20000:91]
		
		System.out.println(
			courses.stream()
			     .takeWhile(course -> course.getReviewScore()>=95)
			     .collect(Collectors.toList()));
		//[Spring:20000:98, Spring Boot:18000:95, API:22000:97, Microservices:25000:96]

		System.out.println(
				courses.stream()
				     .dropWhile(course -> course.getReviewScore()>=95)
				     .collect(Collectors.toList()));
		//[FullStack:14000:91, AWS:21000:92, Azure:21000:99, Docker:20000:92, Kubernetes:20000:91]

		System.out.println(
				courses.stream()
				.max(comparingByNoOfStudentsAndNoOfReviews));
		//Optional[FullStack:14000:91]

		System.out.println(
				courses.stream()
				.min(comparingByNoOfStudentsAndNoOfReviews)
				.orElse(new Course("Kubernetes", "Cloud", 91, 20000))
				);
				
		//Optional[Microservices:25000:96]
		//Microservices:25000:96
	
		System.out.println(
			courses.stream()
			.filter(reviewScoreLessThan90Predicate)
			.min(comparingByNoOfStudentsAndNoOfReviews)
			.orElse(new Course("Kubernetes", "Cloud", 91, 20000))
				);
		//Optional.empty
		//Kubernetes:20000:91
		
		System.out.println(
				courses.stream()
				.filter(reviewScoreLessThan90Predicate)
				.findFirst()
					);//Optional.empty
		

		System.out.println(
				courses.stream()
				.filter(reviewScoreGreaterThan95Predicate)
				.findFirst()
					);//Optional[Spring:20000:98]

		System.out.println(
				courses.stream()
				.filter(reviewScoreGreaterThan95Predicate)
				.findAny()
					);//Optional[Spring:20000:98]

		System.out.println(
				courses.stream()
				.filter(reviewScoreGreaterThan95Predicate)
				.mapToInt(Course::getNoOfStudents)
				.sum());//88000

		System.out.println(
				courses.stream()
				.filter(reviewScoreGreaterThan95Predicate)
				.mapToInt(Course::getNoOfStudents)
				.average());//OptionalDouble[22000.0]

		System.out.println(
				courses.stream()
				.filter(reviewScoreGreaterThan95Predicate)
				.mapToInt(Course::getNoOfStudents)
				.count());//4

		System.out.println(
				courses.stream()
				.filter(reviewScoreGreaterThan95Predicate)
				.mapToInt(Course::getNoOfStudents)
				.max());//OptionalInt[25000]
		
		System.out.println(
				courses.stream()
				.collect(Collectors.groupingBy(Course::getCategory)));
		//{Cloud=[AWS:21000:92, Azure:21000:99, Docker:20000:92, Kubernetes:20000:91], 
		//  FullStack=[FullStack:14000:91], 
		// Microservices=[API:22000:97, Microservices:25000:96],
		// Framework=[Spring:20000:98, Spring Boot:18000:95]}

		System.out.println(
				courses.stream()
				.collect(Collectors.groupingBy(Course::getCategory, Collectors.counting())));
		//{Cloud=4, FullStack=1, Microservices=2, Framework=2}

		System.out.println(
				courses.stream()
				.collect(Collectors.groupingBy(Course::getCategory, 
						Collectors.maxBy(Comparator.comparing(Course::getReviewScore)))));
		//{Cloud=Optional[Azure:21000:99], FullStack=Optional[FullStack:14000:91], Microservices=Optional[API:22000:97], Framework=Optional[Spring:20000:98]}

		System.out.println(
				courses.stream()
				.collect(Collectors.groupingBy(Course::getCategory, 
						Collectors.mapping(Course::getName, Collectors.toList()))));
		//{Cloud=[AWS, Azure, Docker, Kubernetes], FullStack=[FullStack], Microservices=[API, Microservices], Framework=[Spring, Spring Boot]}
		
		
		Predicate<Course> reviewScoreGreaterThan95Predicate2 
						= createPredicateWithCutoffReviewScore(95);

		Predicate<Course> reviewScoreGreaterThan90Predicate2 
						= createPredicateWithCutoffReviewScore(90);

	}

	private static Predicate<Course> createPredicateWithCutoffReviewScore(int cutoffReviewScore) {
		return course -> course.getReviewScore() > cutoffReviewScore;
	}
	

}
```

***

### Examples of working with primitive types
```Java
import java.util.Arrays;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class FP06_1Structured {

    public static void main(String[] args) {

        // Creating a stream of object without the need to create a List first
        Stream.of(12,3,4,67,13,14,15,2,8,9,79,100,0).count();
        Stream.of(12,3,4,67,13,14,15,2,8,9,79,100,0).reduce(0, Integer::sum);

        // Creating a stream of int from an int array
        int[] arrayOfInt = {1,5,13,12,76,98,25,15};
        Arrays.stream(arrayOfInt).sum();
        Arrays.stream(arrayOfInt).average();
        Arrays.stream(arrayOfInt).min();

        // Iterating on a stream of int
        IntStream.range(1,10).sum(); // 1-9
        IntStream.rangeClosed(1,10).sum(); // 1-10
        IntStream.iterate(1, e -> e+2).limit(10).peek(System.out::println).sum(); // Will print: 1,3,5,7,9,11,13,15,17,19 and will sum all those numbers

        // Creating a List out of stream of primitive type
        IntStream.range(0, 20).boxed().collect(Collectors.toList());

        // Mapping stream elements to other objects
        IntStream.range(1,10).mapToObj(String::valueOf).forEach(System.out::println);
    }
}
```

***

### Examples of Joining Strings, using flatMap, Intermediate Stream Operations and Improving Performance with Parallelization of Streams
```Java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
import java.util.stream.LongStream;
import java.util.stream.Stream;

public class FP07_1Structured {

    public static void main(String[] args) {

        // Using Collectors.joining() , the next 2 lines will print:
        // Spring Spring boot API Microservices AWS PCF Azure Docker Kubernetes
        List<String> cources = List.of("Spring", "Spring boot", "API", "Microservices", "AWS", "PCF", "Azure", "Docker", "Kubernetes");
        System.out.println(cources.stream().collect(Collectors.joining(" ")));

        // Using flatMap(), the next line of code will print the distinct characters in the courses names
        // In this example, each element of Stream replaced with content of mapped stream Mapping function -> Arrays::stream
        // ["S","p","r","i","n","g"] => "S","p","r","i","n","g"
        // ["A","W","S"] => "A","W","S"
        cources.stream().map(cource -> cource.split("")).flatMap(Arrays::stream).distinct().collect(Collectors.toList());

        // The next example of using Intermediate Stream Operations (peek() , filter(), map() etc.) are being executed only when
        // the terminal operation (a method applied to a stream as the final step) exists in the end (findFirst())
        // The next example will print:
        //Spring
        //Spring boot
        //API
        //Microservices
        //MICROSERVICES
        cources.stream().peek(System.out::println).filter(cource ->cource.length()>11).map(String::toUpperCase).peek(System.out::println).findFirst();

        // Improving Performance with Parallelization of Streams
        long time = System.currentTimeMillis();
        // Sum calculation of numbers in the range between 0 to 1000000000 took 2157 mSec
        System.out.println(LongStream.range(0,1000000000).sum());
        System.out.println(System.currentTimeMillis() - time);
        time = System.currentTimeMillis();
        // Sum calculation of numbers in the range between 0 to 1000000000 using parallelization took 111 mSec (!!!) (depends on # of processor's cores)
        System.out.println(LongStream.range(0,1000000000).parallel().sum());
        System.out.println(System.currentTimeMillis() - time);
    }

}
```

***

### Modifying lists with replaceAll() and removeIf()
```Java
import java.util.ArrayList;
import java.util.List;

public class FP08_1Structured {

    public static void main(String[] args) {

        // Changing ALL the elements in the list to upper case
        List<String> cources = List.of("Spring", "Spring boot", "API", "Microservices", "AWS", "PCF", "Azure", "Docker", "Kubernetes");
        List<String> modifyableCources = new ArrayList<String>(cources);
        modifyableCources.replaceAll(str -> str.toUpperCase());
        System.out.println(modifyableCources);

        // Removing elements in the list which their length is less than 6
        modifyableCources.removeIf(course -> course.length()<6);
        System.out.println(modifyableCources);
    }
}
```

***

### Playing with Files using Functional Programming
```Java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Arrays;

public class FP08_2Structured {

    public static void main(String[] args) {

        try {
            // The next code line prints all the distinct words in a .txt file in sorted order
            Files.lines(Paths.get("FileSample.txt"))
                    .map(str -> str.split(" "))
                    .flatMap(Arrays::stream)
                    .distinct()
                    .sorted()
                    .forEach(System.out::println);

            // The next code line prints all the sub-directories of the current directory
            Files.list(Paths.get("."))
                    .filter(Files::isDirectory)
                    .forEach(System.out::println);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

***

### Threads using Functional Programming
```Java
public class FP08_3Structured {

    public static void main(String[] args) {

//        Runnable runnable = new Runnable() {
//            @Override
//            public void run() {
//                for(int i=0 ; i<10000 ; i++) {
//                    System.out.println(Thread.currentThread().getId() + ":" + i);
//                }
//            }
//        };
        
        Runnable runnable = () -> {
            for(int i=0 ; i<10000 ; i++) {
                System.out.println(Thread.currentThread().getId() + ":" + i);
            }  
        };

        Thread thread1 = new Thread(runnable);
        thread1.start();

        Thread thread2 = new Thread(runnable);
        thread2.start();

        Thread thread3 = new Thread(runnable);
        thread3.start();
    }
}
```