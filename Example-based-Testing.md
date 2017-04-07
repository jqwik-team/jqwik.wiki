## Testing Problem
I want to be able to specify examples of how to use a program or a piece of it and execute this example automatically in order to check if it still works.

## Jqwik's Solution
Write a method annotated with @Example:

    import net.jqwik.api.Example
    class MyExamples {
        @Example
        void createAnObjectWithConstructor() {
            new MyObject();
        }
    }

## Rationale
Having an annotation that marks any method that is not private as an executable example 
has proven to be an easy to use way of classifying code as part of the specification.

Given the focus on _examples_ makes `@Example` a suitable name for the annotation. 
Moreover, it prevents the clash with the common `@Test` annotation from other engines.