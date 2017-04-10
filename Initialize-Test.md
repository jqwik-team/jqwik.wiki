## Testing Problem

Given a set of examples or properties, each example or property should start
with a fresh state so that examples and properties within the same class
are independent from each other.

## Jqwik's Solution

Jqwik will instantiate the container class for each and every example or property
method. Thus, you can use Java's mechanism of member initialization and constructors
to perform everything that needs to be setup before each test run.

    import net.jqwik.api.properties.*
    class MyTests {

        MyTests() {
          // do setup
        }

        @Property
        boolean myProperty(...) {
          return ...;
        }

        @Example
        void myExample() {
          ...
        }
    }

## Rationale

Having decided for an instance-per-method lifecycle, setup comes for free
and does not require an additional construct. Since instances are being
created shortly before running an example or property there is no runtime overhead
in terms of heap space allocated too long or too early.

## Drawbacks

Developers used to JUnit or TestNG might miss the explicitness of an additional
annotation like @Before or @BeforeEach.

### Related Pages

[[Tear Down for each Test|Tear-Down-Test]]
