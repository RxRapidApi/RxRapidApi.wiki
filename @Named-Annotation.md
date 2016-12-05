Every method parameter needs an ```@Named``` annotation to match the documented API on the [RapidApi](https://www.rapidapi.com/) website.  The actual method parameters dont get sent to the server so feel free to name them however best documents the API locally.

The ```@Named``` annotation also has a second use - normally the ```@ApiPackage``` and the method name equate to the "package" and "block" parameters RapidApi needs to call your API.  If you want to override this default behavior you can specify an ```@Named``` annotation on the Java interface method.  For example

```java
@Application(project = "<project name>", key = "<api key>")
@ApiPackage("SpotifyPublicAPI")
public interface SpotifyApi {

    @Named("searchAlbums")
    Observable<Map<String, Object>> doThatSpotifyThing(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}
```

## Notes

The ```build()``` method will throw an **IllegalArgumentException** if a required annotation is missing.  So if you specify an ```@Named``` annotation, be sure to give it a value.