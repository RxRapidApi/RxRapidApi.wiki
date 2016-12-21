# Notes

The Slack API example was a good place to show off a few things 
- file uploads
- how to handle a Rapid API response that was a ```String``` containing actual JSON.
- option parameters can simply be dropped from the service interface.
- ```@Required``` is *optional* if you dont want to enforce any error checking at runtime.

# Code
## Service interface
```java
@ApiPackage("Slack")
@DefaultParameters("token")
public interface SlackApi {
    Observable<Map<String, Object>> uploadFile(
            @Named("file") File upload,
            @Named("filename") String filename
    );
}
```
Two things to notice - firstly there is a default parameter defined - the "token" will be sent with every request and that takes it out of the ```uploadFile()``` method signature to focus attention on what specifically is needed for that service call.

Secondly, note that the ```file``` parameter is of type ```File``` - this is the indicator to the API that it needs to read the file and upload it.  Nothing else is required.

## Client Code
Setup - note the default parameter value is setup for all calls we make.
```java
slackApi = new RxRapidApiBuilder()
        .application(<project>, <api key>)
        .endpoint(SlackApi.class)
        .defaultValue("token", System.getProperty("slack.api.key"))
        .build();
```
and the call
```java
private void tryTheSlackApi() {
    FileChooser fileChooser = new FileChooser();
    fileChooser.setTitle("Open Upload File");
    File file = fileChooser.showOpenDialog(primaryStage);
    if (file != null) {
        slackApi.uploadFile(file, file.getName())
                .subscribeOn(Schedulers.newThread())
                .map(r -> (String) r.get("success"))
                .map(this::slackFileResponse)
                .doOnNext(System.out::println)
                .subscribe();
    }
}

private SlackFileResponse slackFileResponse(String serverResponse) {
    return new Gson().fromJson(serverResponse, SlackFileResponse.class);
}
```
Parsing the JSON string is simple, and the stream of operations can be type-safe after the ```map(this::slackFileResponse)``` step.