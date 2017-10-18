Welcome to the Reality Check wiki!

New Feature Ideas

### assertCollections

`import com.google.common.collect.Ordering;`

`public static <T> void assertCollections(Collection<?> actual, Collection<T> expected) {`
    
   `Ordering<T> ordering = Ordering.from(Comparator.comparing(Object::toString));`

    List<T> sortedActuals = ordering.sortedCopy((Collection<T>) actual);

    List<T> sortedExpected = ordering.sortedCopy(expected);

    assertThat(sortedActuals, is(sortedExpected));
`}`

### Iterables

### POJO assertions

### JSON assertions

### java.util.Optional matchers

### Future matchers





