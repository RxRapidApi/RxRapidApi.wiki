The ```@Application``` annotation needs to match with an application you have created in your [RapidApi](https://www.rapidapi.com/) account.  It takes 2 parameters, the project name and the assigned API key.

The ```@Application``` annotation can be placed at the class level:
```java
@Application(project = "<project>", key = "<api key>")
public interface SpotifyApi {

    @ApiPackage("SpotifyPublicAPI")
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}
```
or at the method level
```java
public interface SpotifyApi {

    @Application(project = "<project>", key = "<api key>")
    @ApiPackage("SpotifyPublicAPI")
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}
```

As a rule, the configuration value closest to the final service call takes precedence.  That means if you place it on both *class* and *method*, the **method** value takes precedence.

```java
@Application(project = "<ignored project>", key = "<ignored api key>")
public interface SpotifyApi {

    @Application(project = "<actually used project>", key = "<actually used api key>")
    @ApiPackage("SpotifyPublicAPI")
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}
```

This configuration rule means that the final value given to the **builder** takes final precedence over any annotations that might be present:

```java
@Application(project = "<ignored project>", key = "<ignored api key>")
public interface SpotifyApi {

    @Application(project = "<also ignored project>", key = "<also ignored api key>")
    @ApiPackage("SpotifyPublicAPI")
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}

...

SpotifyApi api = new RxRapidApiBuilder()
    .application(ACTUAL_PROJECT, ACTUAL_API_KEY)
    .endpoint(SpotifyApi.class)
    .build();
```

## Note

The search path for a value will move back up the hierarchy - a missing value at the builder will cause the *method* value to be used.  A missing value on the *method* will cause the *class* value to be used.

The ```build()``` method will throw an **IllegalArgumentException** if a required value is missing (ie, no annotation and nothing passed to the builder).
