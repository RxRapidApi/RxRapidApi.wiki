The ```@ApiPackage``` comes from the [RapidApi](https://www.rapidapi.com/) documentation for the API you are interested in calling.

The ```@ApiPackage``` annotation can be placed at the class level:
```java
@Application(project = "<project>", key = "<api key>")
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
or at the method level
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

As a rule, the configuration value closest to the final service call takes precedence.  That means if you place it on both *class* and *method*, the **method** value takes precedence.

```java
@Application(project = "<project>", key = "<api key>")
@ApiPackage("<ignored>")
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

This configuration rule means that the final value given to the **builder** takes final precedence over any annotations that might be present:

```java
@Application(project = "<project>", key = "<api key>")
@ApiPackage("<ignored>")
public interface SpotifyApi {

    @ApiPackage("<also ignored>")
    Observable<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}

...

SpotifyApi api = new RxRapidApiBuilder()
    .apiPackage(ACTUAL_PACKAGE)
    .endpoint(SpotifyApi.class)
    .build();
```

## Note

The search path for a value will move back up the hierarchy - a missing value at the builder will cause the *method* value to be used.  A missing value on the *method* will cause the *class* value to be used.

The ```build()``` method will throw an **IllegalArgumentException** if a required value is missing (ie, no annotation and nothing passed to the builder).
