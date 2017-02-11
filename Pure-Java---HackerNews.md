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
    //region Lists of categorized item ids
    Observable<List<Long>> getNewStories();

    Observable<List<Long>> getBestStories();

    Observable<List<Long>> getAskStories();

    Observable<List<Long>> getShowStories();

    Observable<List<Long>> getJobStories();

    Observable<List<Long>> getUpdates();
    // endregion

    Observable<Map<String, Object>> getUser(@Required @Named("username") String username);

    Observable<Map<String, Object>> getItem(@Required @Named("itemId") Long item);
}
```
Client code to call the service
```java
hackerNewsApi.getNewStories()
    .subscribeOn(Schedulers.newThread())
    .flatMap(Observable::from)
    .take(5)
    .flatMap(hackerNewsApi::getItem)
    .map(new SuccessMapper<Map<String, Object>>())
    .toList()
    .observeOn(JavaFxScheduler.getInstance())
    .subscribe(System.out::println);
```

# Notes
- the ```subscribeOn``` triggers the call to be on a new background thread, the ```observeOn``` bounces us back to the JavaFX main thread ready to update the GUI.
- the call to ```flatMap``` creates a new *Observable* from the list of ```Long``` objects returned.  The ```onNext``` method will be called for each one.
- each of these ```Long``` ID values are passed to ```getItem()``` to actually load the item from the API.
- finally we translate the returned success ```Map``` from the RapidAPI compatible format to one we can use directly.

