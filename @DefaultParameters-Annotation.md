The goal of the ```@DefaultParameters``` annotation is to reduce "noise" in the service interface and the method calls in client code.  The list of defaults defined at *class* level is combined with those at each *method* level to determine the list of defaulted parameters for a given service call.  All values have to be provided when the service interface is created.  This removes the need to litter every method in a given service interface with an API key, for instance.

Default values for the annotated ```@DefaultParameters``` have to be provided at construction time by either calling
- ```defaultValues()``` on the builder, passing a map
- ```defaultValue()``` on the builder, passing a single key + value pair

*Note:* both builder methods have the option of passing a method name in addition to the keys+values.  Any keys associated with a method take precedence over the same value passed as a class level default.

# Example 1

```java
@DefaultParameters("api_key")
public interface SomeApi {
    Observable<Map<String, Object>> getSomethingInteresting(
            @Named("count") String count
    );

    Observable<Map<String, Object>> getSomethingLessInteresting(
            @Named("id") String theId,
            @Named("count") String count,
    );
}
```
Both of these service interfaces need an ```api_key```, which will be provided at construction time:
```java
    SomeApi someApi = new RxRapidApiBuilder()
            .application(PROJECT, RAPID_API_KEY)
            .defaultValue("api_key", "123-456-789")
            .endpoint(SomeApi.class)
            .build();
```
Every call to ```someApi.getSomethingInteresting()``` or ```someApi.getSomethingLessInteresting()``` will now carry an extra parameter with it.

# Example 2
```java
@Application(project = "a", key = "b")
@DefaultParameters({"key1", "key2"})
@ApiPackage("c")
public interface MultipleDefaultNames {
    @DefaultParameters({"key3", "key4"})
    Observable<Map<String, Object>> someMethod();

    @DefaultParameters("key5")
    Observable<Map<String, Object>> someOtherMethod();
}
```
The default parameter names are collected for each method
- ```someMethod()``` - four defaults: key1, key2, key3 and key4
- ```someOtherMethod()``` - three defaults: key1, key2 and key5

All five need to be provided when constructing the service interface

```java
MultipleDefaultNames api = new RxRapidApiBuilder()
    .application(PROJECT, RAPID_API_KEY)
    .defaultValue("key1", "123-456-789")
    .defaultValue("key2", "a_value")
    .defaultValues(new HashMap<String, String>() {{
        put("key3", "banana");
        put("key4", "mango");
    }})
    .defaultValue("someOtherMethod", "key5", "secret_value")
    .endpoint(MultipleDefaultNames.class)
    .build();
```
