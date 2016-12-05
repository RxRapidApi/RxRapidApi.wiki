[RapidApi](https://www.rapidapi.com/) with a sprinkle of [RxJava](https://github.com/ReactiveX/RxJava) and just a touch of [Retrofit](https://github.com/square/retrofit) inspired syntax.

## Download

RxRapidApi is available on *jcenter* via Gradle
```
compile 'com.gatebuzz:rxrapidapi:0.5.2'
```
or maven
```xml
<dependency>
  <groupId>com.gatebuzz</groupId>
  <artifactId>rxrapidapi</artifactId>
  <version>0.5.2</version>
  <type>pom</type>
</dependency>
```

## Create an application on Rapid API

Jump over to [RapidApi](https://www.rapidapi.com/) and create a project - you will need the project name and the API key to define your first interface.

## Define a service API interface

Calling a service is as easy as defining a Java interface with a few annotations:

```java
@Application(project = "<your project name>", key = "<your api key>")
public interface SpotifyApi {

    @ApiPackage("SpotifyPublicAPI")
    Single<Map<String, Object>> searchAlbums(
            @Named("query") String query,
            @Named("market") String market,
            @Named("limit") String limit,
            @Named("offset") String offset
    );

}
```

You will want to create the service interface and hold on to it:

```java
SpotifyApi serviceApi = RxRapidApiBuilder.from(SpotifyApi.class);
```

Then when you want the data, you can make the service call:

```java
spotifyApi.searchAlbums("The Rolling Stones", "", "", "")
        .subscribeOn(Schedulers.newThread())
        .observeOn(AndroidSchedulers.mainThread())
        .subscribe(new Action1<Map<String, Object>>() {
            @Override
            public void call(Map<String, Object> result) {
                // Use the data
            }
        });
```