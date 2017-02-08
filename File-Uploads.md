The SDK supports uploading files as part of a service request.  For example, I might define a pair of interface methods for the Slack API which point at the same service endpoint:
```java
@ApiPackage("Slack")
@DefaultParameters("token")
public interface SlackApi {
    Observable<Map<String, Object>> uploadFile(
            @Named("file") File upload,
            @Named("filename") String filename
    );

    @Named("uploadFile")
    Observable<Map<String, Object>> uploadFileUsingStream(
            @Named("file") InputStream upload,
            @Named("filename") String filename
    );
}
```

Simply by declaring that the method parameter is of type ```File``` or ```InputStream``` is enough for the SDK to know that the file contents should be uploaded.