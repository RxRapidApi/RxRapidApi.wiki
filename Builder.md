We've already seen the simplest way to obtain a service API interface; the static ```from()``` method assumes that the interface contains all the configuration needed.

```java
SpotifyApi serviceApi = RxRapidApiBuilder.from(SpotifyApi.class);
```

The builder can also be used to configure other aspects of the API interface.  Looking deeper into the convenience method, under the surface it is calling other methods for you:

```java
SpotifyApi serviceApi = new RxRapidApiBuilder().endpoint(SpotifyApi.class).build();
```

## Application
The application and API package are configurable through the builder and values passed to the builder take precedence over whatever may (or may not) be on the interface.  This means you can actually define a much more streamlined interface, dropping the ```@Application``` annotation for instance:
```java
@ApiPackage("SpotifyPublicAPI")
public interface SpotifyApi {
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );
}
```
And moving it to code:
```java
SpotifyApi serviceApi = new RxRapidApiBuilder()
    .application("<project name>", "<api key>")
    .endpoint(SpotifyApi.class).build();
```

This makes the service interface suitable for sharing among teams as it strips the personal details out and moves them to the final point of actual usage.

## Api Package
Its also possible to drop the ```@ApiPackage``` annotation:

```java
@Application(project = "<project>", key = "<key>")
public interface SpotifyApi {
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );
}
```

and allowing the builder to take care of it

```java
SpotifyApi serviceApi = new RxRapidApiBuilder()
    .apiPackage("SpotifyPublicAPI")
    .endpoint(SpotifyApi.class).build();
```

or even use a very bare bones definition:

```java
public interface SpotifyApi {
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );
}
```

and do it all in code:

```java
SpotifyApi serviceApi = new RxRapidApiBuilder()
    .application("<project name>", "<api key>")
    .apiPackage("SpotifyPublicAPI")
    .endpoint(SpotifyApi.class).build();
```

## Default Parameters

Suppose we have a service interface where the same parameter is repeated multiple times.
```java
@ApiPackage("ExampleAPI")
public interface SomeApi {
    Observable<Map<String, Object>> getSomethingInteresting(
            @Named("api_key") String key,
            @Named("count") String count
    );

    Observable<Map<String, Object>> getSomethingLessInteresting(
            @Named("api_key") String key,
            @Named("id") String theId,
            @Named("count") String count,
    );
}
```
This can be simplified by applying the ```@DefaultParameters``` annotation
```java
@ApiPackage("ExampleAPI")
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

Default parameter values can either be provided as a map or value-by-value.  For example
```java
SomeApi serviceApi = new RxRapidApiBuilder()
    .application("<project name>", "<api key>")
    .defaultValues(new HashMap<String, String>() {{
        put("key1", "value1");
        put("key2", "value2");
    }})
    .endpoint(SomeApi.class)
    .build();
```
or
```java
SomeApi serviceApi = new RxRapidApiBuilder()
    .application("<project name>", "<api key>")
    .defaultValue("key1", "value2")
    .defaultValue("key2", "value2")
    .endpoint(SomeApi.class)
    .build();
```

If the values might vary from method to method then the values can be associated with a particular method name:
```java
SomeApi serviceApi = new RxRapidApiBuilder()
    .application("<project name>", "<api key>")
    .defaultValues("getSomethingInteresting", new HashMap<String, String>() {{
        put("key1", "value1");
        put("key2", "value2");
    }})
    .defaultValue("getSomethingInteresting", "key3", "value3")
    .endpoint(SomeApi.class)
    .build();
```
*Note:* Values specified for a given method will override ones at the class level.

## Advanced Options

For those who want control at a low-level, the builder provides methods to override the JSON parsing (```gson()```) and the underlying network calls (```okHttpClient()```).

If you are running a hosted instance of RapidApi, then the ```server()``` method will allow you to configure where RapidApi is deployed.