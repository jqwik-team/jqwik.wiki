## Testing Problem
I want to be able to specify properties that should hold for a program or a piece of it and check this property automatically in order to see if it still works.

## Jqwik's Solution
Write a method annotated with @Property that returns a boolean value:

    import net.jqwik.api.properties.Property
    class ArrayListProperties {
        @Property
        boolean aNewArrayListIsEmpty() {
            return new ArrayList().isEmpty();
        }
    }

## Rationale
Having an annotation that marks a property is symmetrical to how examples work.

Using a boolean as a return value makes it very straightforward to formulate a property
without having to use an additional assertion construct or library. And it still allows to use
one if necessary.

### Related Pages

[[For-All-Parameters|Property-Testing:For-All-Parameters]]
