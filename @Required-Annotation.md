The ```@Required``` annotation ensures that required parameters in an API call are not passed ```null``` values.  It also serves as documentation on the interface definition.  For instance, from the ```SlackApi```

```java
Observable<Map<String, Object>> getChannelHistory(
        @Required @Named("channel") String channel,
        @Named("latest") Long latest,
        @Named("oldest") Long oldest,
        @Named("inclusive") Boolean inclusive,
        @Named("count") Integer count,
        @Named("unreads") Boolean unreads
);
```

It's obvious to the caller that the *channel* parameter is required and the others are optional.