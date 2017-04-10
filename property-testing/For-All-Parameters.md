## Testing Problem

A program's property can often be best described over a range of inputs or variables,
e.g. "FizzBuzz will return the word 'Fizz' for all numbers divisible by 3".

Sometimes it's more than one variable piece that must be considered when
specifying a property, e.g. "CompareString works on any two strings regardless their
length".

## Jqwik's Solution

A @Property test method can have one or more parameters that are annotated with
@ForAll:

    import net.jqwik.api.properties.*
    class StringComparisonProperties {
        @Property
        boolean compareStringWorksOnAllLengthOfStrings(
          @ForAll String left, @ForAll String right) {
            return compareString(left, right) instanceof ComparisonResult;
        }
    }

Under the hood Jqwik will figure out a set of values to try against
the given property method.

## Rationale

Using parameters is a natural way in Java to express that someting can vary.

Requiring to annotate a parameter with @ForAll communicates the purpose of
this parameter and keep the option to have different kind of parameters as well.

### Related Pages

[[Tear Down for each Test|Tear-Down-Test]]
