# Build-in
Currently, Navi provides following build-in matchers：
1. EqualMatcher
1. VersionMatcher
1. IntersectMatcher

## EqualMatcher
With EqualMatcher, you can compare a property value from the request object with the expected value (1 or N). If the property value from the request object equals with the expected value, this match operation will be accepted, otherwise rejected.

**EqualMatcher with a single expect value:**
```java
@EqualMatcher(property = "name", value = "stark")
public class MyFunction implements Function {
}

// The following request is matched with above EqualMatcher
MyRequest myRequest = new MyRequest();
myRequest.setName("stark");
```

**EqualMatcher with multi expect values:**
```java
@EqualMatcher(property = "name", value = {"stark", "thor"})
public class MyFunction implements Function {
}

// The following request is matched with above EqualMatcher
MyRequest myRequest = new MyRequest();
myRequest.setName("stark");
```