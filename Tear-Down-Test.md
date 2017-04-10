## Testing Problem

Sometimes an exmaple or property requires some ressources to be freed or torn
down regardless of test success or failure. Very often this tear down is
related to something being initialized for each test.

## Jqwik's Solution

Since Java 7 the interface `java.lang.AutoCloseable` exists, which can
for example be used in try with ressource constructs. Jqwik uses this
interface and will invoke the close-Method after each test invokation.

    import net.jqwik.api.properties.*
    class MyTests implements AutoCloseable {

      @Property
      boolean myProperty(...) {
        return ...;
      }

      @Example
      void myExample() {
        ...
      }

      @Override
      public void close() {
        // tear down code
      }
    }

## Rationale

Re-Using an already existing language mechanism seems like a low-cost approach
to a testing problem that does not show up too often when aiming for
a micro-tests heavy test suite.

## Drawbacks

Developers used to JUnit or TestNG might miss the explicitness of an additional
annotation like @AfterEach.

## Further Discussion

Since many existing classes already implement `AutoCloseable` Jqwik could
call `close` on member variables that support it automatically.


### Related Pages

[[Initialize for each Test|Initialize-Test]]
