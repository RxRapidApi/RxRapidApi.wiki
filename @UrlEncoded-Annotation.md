Service parameters can be marked ```@UrlEncoded``` if the service you are trying to call requires data in this format. For example:

```java
@Application(project = "<project name>", key = "<api key>")
public interface ZillowApi {

    @ApiPackage("Zillow")
    Observable<Map<String, Object>> getSearchResults(
            @Named("rentzestimate") String rentEstimate,
            @Named("zwsId") String zillowWebServiceId,
            @Named("address") @UrlEncoded String address,
            @Named("citystatezip") String cityStateZip
    );

}
```