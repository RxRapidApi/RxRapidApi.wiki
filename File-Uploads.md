The SDK supports uploading files as part of a service request.  For example, I might define an endpoint for the Slack API:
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

Simply by declaring that the method parameter is of type ```File``` is enough for the SDK to know that it should be uploaded.