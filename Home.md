# What is Navi

Navi, the name is short for "Navigation" or "Navigator", which means it can help to navigate the call flow to find appropriate components in a complex business system.

So in the brief, **Navi is a framework which provides annotation-based components selection function.**

With Navi, developers can build complex business systems with good mantainability and extendability.

Navi is easy to use and also provide custom mechanisms.

# What is Navi for

At the beginning, most of business systems were simple, may be just a bunch of CRUD operations. But along with the business growth, the logic will become to be more and more complex. After several iterations, for one function, there will be a mount of logic branches:

```JAVA
public class OrderService {
    public OrderCreateResult createOrder(OrderCreateRequest req) {
        Order order = Order.create(req);
        
        if (req.getClientType().equals(ANDROID)) {
            // Do for the common android client.
            if (Version.create("1.0.0", "2.0.0").within(req.getClientVersion()) {
                 // Do for android client v1.
            } else if (Version.create("2.0.0", "3.0.0").within(req.getClientVersion()) {
                 // DO for android client v2.
            } else {
                 // Do for other versions android client.
            }
        }
    
        if (req.getClientType().equals(H5)) {
            // Do for H5.
        }
    
        orderRepository.save(order);
    
        return OrderCreateResponse.create(order, req);
    }
}
```

The above snippet is just a sample to show a business system which contains some logic branches. The real world will far more complex than that.

The code which likes the above one will have a lot of problems. The major problems are:

1. Violate Single Responsibility Principle
2. Violate Open/Close Principle

And the other problems involves readability is bad, maintainability is bad, hard to test...

#How to Solve

So what an ideal code looks like:

```java
interface OrderCreateHandler {
    void handle(Order order, OrderCreateRequest request);
}

@EqualMatcher(property = "clientType", value = "android")
@VersionMatcher(range = "[1.0.0,2.0.0)")
class AndroidV1Handler implments OrderCreateHandler {
    void handle(Order order, OrderCreateRequest request) {
    }
}

@EqualMatcher(property = "clientType", value = "android")
@VersionMatcher(range = "[2.0.0,3.0.0)")
class AndroidV2Handler implments OrderCreateHandler {
    void handle(Order order, OrderCreateRequest request) {
    }
}

@EqualMatcher(property = "clientType", value = "android")
@VersionMatcher(range = "[3.0.0,*)")
class AndroidLatestHandler implments OrderCreateHandler {
    void handle(Order order, OrderCreateRequest request) {
    }
}

@EqualMatcher(property = "clientType", value = "h5")
class H5Handler implments OrderCreateHandler {
    void handle(Order order, OrderCreateRequest request) {
    }
}

public class OrderService {
    public OrderCreateResult createOrder(OrderCreateRequest req) {
        Order order = Order.create(req);
        
        OrderCreateHandler handler = selector.select(req, OrderCreateHandler.class);
        if (handler != null) {
            handler.handle(order, req);
        }
    
        orderRepository.save(order);
    
        return OrderCreateResponse.create(order, req);
    }
}
```

Within a business call flow, several stages can be defined. In the above sample, the order creation is a business call flow, and it has a stage defined by an interface `OrderCreateHandler` (for simple, we just define one stage). This interface (stage) can have several implementations, like `AndroidV1Handler`, `H5Handler` to used to handle different scenarios.

For a concrete scenario, how to select an appropriate implementation? Navi provides a solution.

Navi provides a mechanism based on Annotation. There are some annotations build-in Navi called "Matcher", like `EqualMatcher`, `VersionMatcher`. Implementations add matchers on it to define in which scenario should use this implementation.