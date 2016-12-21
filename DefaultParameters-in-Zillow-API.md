# Notes
Every method of this interface needs the "Zillow Web Service ID" passed with the request.  This made it a great candidate for the new ```@DefaultParameters``` annotation.  The goal is to reduce duplication, so although it could go on every method (reducing noise in the client code) there is a better option: place it at the class level and the *interface* benefits from the removal of duplication too.

This API also showcases that some parameters 
- are also automatically URL encoded (see ```getSearchResults``` and ```getDeepSearchResults```)
- are required - passing a null value at runtime will result in an exception (see ```getSearchResults```)

# API Interface
```java
@ApiPackage("Zillow")
@DefaultParameters("zwsId")
public interface ZillowApi {

    Observable<Map<String, Object>> getZestimate(
            @Named("zpid") String propertyId,
            @Named("rentzestimate") String rentEstimate
    );

    Observable<Map<String, Object>> getSearchResults(
            @Named("address") @Required @UrlEncoded String address,
            @Named("citystatezip") @Required String cityStateZip,
            @Named("rentzestimate") String rentEstimate
    );

    Observable<Map<String, Object>> getChart(
            @Named("zpid") @Required String propertyId,
            @Named("unitType") @Required String unitType,
            @Named("width") String width,
            @Named("height") String height,
            @Named("chartDuration") String chartDuration
    );

    Observable<Map<String, Object>> getComps(
            @Named("zpid") @Required String propertyId,
            @Named("count") @Required String count,
            @Named("rentzestimate") String rentEstimate
    );

    Observable<Map<String, Object>> getDeepComps(
            @Named("zpid") @Required String propertyId,
            @Named("count") @Required String count,
            @Named("rentzestimate") String rentEstimate
    );

    Observable<Map<String, Object>> getDeepSearchResults(
            @Named("rentzestimate") String rentEstimate,
            @Named("address") @Required @UrlEncoded String address,
            @Named("citystatezip") @Required String cityStateZip
    );

    Observable<Map<String, Object>> getUpdatedPropertyDetails(
            @Named("zpid") @Required String propertyId
    );

    Observable<Map<String, Object>> getRegionChildren(
            @Named("regionId") String regionId,
            @Named("state") String state,
            @Named("county") String county,
            @Named("city") String city,
            @Named("childtype") String childType
    );

    Observable<Map<String, Object>> getRateSummary(
            @Named("state") String state
    );

    Observable<Map<String, Object>> getMonthlyPayments(
            @Named("price") @Required String price,
            @Named("down") String down,
            @Named("dollarsdown") String dollarsDown,
            @Named("zip") String zip
    );

    Observable<Map<String, Object>> calculateMonthlyPaymentsAdvanced(
            @Named("price") String price,
            @Named("down") String down,
            @Named("amount") String amount,
            @Named("rate") String rate,
            @Named("schedule") String schedule,
            @Named("terminmonths") String termInMonths,
            @Named("propertytax") String propertyTax,
            @Named("hazard") String hazard,
            @Named("pmi") String pmi,
            @Named("hoa") String hoa,
            @Named("zip") String zip
    );
}
```