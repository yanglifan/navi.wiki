# What is Navi for?
Navi, the name is short for "Navigation" or "Navigator", which means it can help to navigate the call flow to find appropriate components in a complex business system.

At the beginning, most of business systems were simple, may be just a bunch of CRUD operations. But along with the business growth, the logic will become to be more and more complex. After several iterations, for one function, there will be a mount of logic branches:

```java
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
```