Welcome to the Reality Check wiki!

New Feature Ideas

### Truth
http://www.baeldung.com/google-truth

### assertCollections
* https://github.com/jdereg/java-util/blob/master/src/test/java/com/cedarsoftware/util/TestDeepEquals.java

`import com.google.common.collect.Ordering;`

`public static <T> void assertCollections(Collection<?> actual, Collection<T> expected) {`
    
   `Ordering<T> ordering = Ordering.from(Comparator.comparing(Object::toString));`

    List<T> sortedActuals = ordering.sortedCopy((Collection<T>) actual);

    List<T> sortedExpected = ordering.sortedCopy(expected);

    assertThat(sortedActuals, is(sortedExpected));
`}`

### DeepDifference - Deep & Shallow copies
* https://github.com/jdereg/java-util 

### Date assertions
* https://github.com/jdereg/java-util 

### Iterables

### POJO assertions
* Test POJO Equals: https://github.com/jdereg/java-util/blob/master/src/test/java/com/cedarsoftware/util/TestDeepEquals.java

### JSON assertions
* Check the https://github.com/FasterXML/jackson
* http://www.baeldung.com/jsonassert

### java.util.Optional matchers
* https://github.com/unruly/java-8-matchers

### Future matchers

### REST

###
Check for the actions logic: https://github.com/poetix/fluvius

***

_References_:
This has more ideas than REST practices
https://blog.philipphauer.de/testing-restful-services-java-best-practices/




