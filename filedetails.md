### Description
Retrieve file details by id

### Method name
`TsMessageService#fileDetails`

### Input parameters
long id

### Output fields
```
.TsResponseWrapper<TsFileResponse>
├─ int response_code
├─ String response_status
└─ TsFileResponse response_result
   ├─ long id
   ├─ String link
   ├─ String source
   ├─ long size
   └─ LocalDateTime created
```

### Example
```java
@Component
public class TestComponent {
    private final TsMessageService service;

    public TestComponent(TsMessageService service) {
        this.service = service;
    }

    public void foo() {
        Optional<TsResponseWrapper<TsFileResponse>> fileOpt = service.fileDetails(1);
        if (fileOpt.isPresent()) {
            TsResponseWrapper<TsFileResponse> file = fileOpt.get();
            // ...
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }
}
```
