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
