# Summary
As a user of a pure Java application, I want to view the top 5 new stories from Hacker News.

# User story

**Given** I am viewing a JavaFX screen  
**When** I tap a button  
**Then** I will load the Hacker News items on a background thread so as to not lock up the GUI

# Code
Service API interface
```java
@ApiPackage("HackerNews")
public interface HackerNewsApi {
    Single<Map<String, Object>> getNewStories();

    Single<Map<String, Object>> getBestStories();

    Single<Map<String, Object>> getAskStories();

    Single<Map<String, Object>> getShowStories();

    Single<Map<String, Object>> getJobStories();

    Single<Map<String, Object>> getUpdates();

    Single<Map<String, Object>> getUser(@Named("username") String username);

    Single<Map<String, Object>> getItem(@Named("itemId") Long item);
}
```
Client code to call the service
```java
hackerNewsApi.getNewStories()
    .subscribeOn(Schedulers.newThread()  
    .flatMap(map -> Observable.from((List<Double>) map.get("success")))
    .take(5)
    .map(Double::longValue)
    .flatMap(id -> hackerNewsApi.getItem(id))
    .map(r -> new Story((Map<String, Object>) r.get("success")))
    .observeOn(JavaFxScheduler.getInstance())
    .subscribe(System.out::println);
```

# Notes
- the ```subscribeOn``` triggers the call to be on a new background thread, the ```observeOn``` bounces us back to the JavaFX main thread ready to update the GUI.
- the call to ```flatMap``` creates a new *Observable* from the list of ```Double``` objects returned.  The ```onNext``` method will be called for each one.
- each of the ```Double``` objects are converted to ```Long```
- each of these ```Long``` ID values are passed to ```getItem()``` to actually load the item from the API.
- finally we translate the returned ```Map``` from RapidAPI into our application's domain object

