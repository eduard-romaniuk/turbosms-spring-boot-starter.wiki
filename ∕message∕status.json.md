### Description
Returns messages status

### Method name
`TsMessageService#status`

### Input parameters
interface TsMessageStatusRequest

### Output fields
```
.TsResponseWrapper<List<TsMessageStatusResponse>>
├─ int response_code
├─ String response_status
└─ List response_result
   ├─ int response_code
   ├─ String response_status
   ├─ String message_id
   ├─ String recipient
   ├─ LocalDateTime sent
   ├─ LocalDateTime updated
   ├─ String status
   ├─ String type
   ├─ String rejected_status
   └─ LocalDateTime click_time
```
Also, the next methods were provided:
```java
boolean isStatusEmpty(); // If true - only response_status, response_code and message_id fields will be not-null. Check response_status field for more details
boolean isStatusPresent(); // Opposite for isStatusEmpty()
boolean isSmsMessageStatus(); // If true - rejected_status, click_time fields will be always null
boolean isViberMessageStatus(); // If true - all fields will be available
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
        TsMessageStatusRequest statusRequest;
        statusRequest = new TsMessageStatusRequestImpl(Collections.emptyList());
        statusRequest = TsMessageStatusRequestImpl.of("47ee4a86-604c-e07b-f75c-9acd9d583207");
        statusRequest = new TsMessageStatusRequest() {
            @Override
            public List<String> getMessages() {
                return Collections.emptyList();
            }
        };
        Optional<TsResponseWrapper<List<TsMessageStatusResponse>>> statusOpt = service.status(statusRequest);
        if (statusOpt.isPresent()) {
            TsResponseWrapper<List<TsMessageStatusResponse>> messageStatuses = statusOpt.get();
            for (TsMessageStatusResponse status : messageStatuses.getResponse_result()) {
                if (status.isStatusEmpty()) {
                    System.out.println("Some problems with message. Response status: " + status.getResponse_status());
                } else if (status.isSmsMessageStatus()) {
                    System.out.println("Here is sms message. Last updated at: " + status.getUpdated());
                } else {
                    System.out.println("Here is viber message. Click time: " + status.getClick_time());
                }
            }
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }
}
```
