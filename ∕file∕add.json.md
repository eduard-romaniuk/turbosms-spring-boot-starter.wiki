### Description
Upload file to TurboSMS server. Supported file extensions: doc, docx, rtf, dot, dotx, odt, odf, fodt, txt, pdf, xps, pdax, eps, xls, xlsx, ods, fods, csv, xlsm, xltx, jpg, jpeg, png, gif.

### Method name
`TsMessageService#fileAdd`

### Input parameters
interface TsFileUrlRequest <br/>
interface TsFileDataRequest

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
        Optional<TsResponseWrapper<TsFileResponse>> fileOpt;
        fileOpt = service.fileAdd(TsFileImpl.data("data:..."));
        fileOpt = service.fileAdd(TsFileImpl.url("http://..."));
        if (statusOpt.isPresent()) {
            TsResponseWrapper<TsFileResponse> file = fileOpt.get();
            // ...
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }
}
```
