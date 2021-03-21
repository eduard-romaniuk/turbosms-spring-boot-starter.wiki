### Description
Send message.
Method support three types of messages. Sms and Viber types strictly send messages to chosen platform.
When hybrid type trying to send message to Viber and in case of failure send this message as SMS.
More information you can find in the official documentation.

### Method name
`TsMessageService#send`

### Input parameters
One of the next interfaces: `TsSmsMessage, TsViberMessage, TsHybridMessage`

### Output fields
```
.TsResponseWrapper<List<TsResponseResult>>
├─ int response_code
├─ String response_status
└─ List response_result
   ├─ int response_code
   ├─ String response_status
   ├─ String message_id
   └─ String phone
```

### Example
```java
@Component
public class TestComponent {
    private final TsMessageService service;
    private static final String SMS_SENDER = "";
    private static final String VIBER_SENDER = "";

    public TestComponent(TsMessageService service) {
        this.service = service;
    }

    public void sendSms() {
        TsSmsMessageImpl sms = TsSmsMessageBuilder.from(SMS_SENDER)
                .recipient("+380991112233")
                .text("Hello, TurboSMS")
                .build();
        Optional<TsResponse> response = service.send(sms);
        if(response.isPresent()) {
            for(TsResponseResult responseResult : response.get().getResponse_result()) {
                System.out.println("Message id: " + responseResult.getMessage_id());
            }
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }

    public void sendViber() {
        TsViberMessageImpl viber = TsViberMessageBuilder.from(VIBER_SENDER)
                .countClicks()
                .recipient("+380991112233")
                .text("Hello, TurboSMS")
                .build();
        Optional<TsResponse> response = service.send(viber);
        if(response.isPresent()) {
            for(TsResponseResult responseResult : response.get().getResponse_result()) {
                System.out.println("Message id: " + responseResult.getMessage_id());
            }
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }

    public void sendHybridWithSeparateText() {
        TsHybridMessageImpl hybrid = TsHybridMessageBuilder.from(SMS_SENDER, VIBER_SENDER)
                .recipient("+380991112233")
                .viberSettings()
                    .text("Text for Viber")
                    .countClicks()
                    .build()
                .smsSettings()
                    .text("Text for SMS")
                    .startTime(LocalDateTime.now())
                    .build()
                .build();
        Optional<TsResponse> response = service.send(hybrid);
        if(response.isPresent()) {
            for(TsResponseResult responseResult : response.get().getResponse_result()) {
                System.out.println("Message id: " + responseResult.getMessage_id());
            }
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }

    public void sendHybridWithCommonText() {
        TsHybridMessageImpl hybrid = TsHybridMessageBuilder.from(SMS_SENDER, VIBER_SENDER)
                .recipient("+380991112233")
                .text("Common text")
                .viberSettings()
                    .countClicks()
                    .build()
                .smsSettings()
                    .startTime(LocalDateTime.now())
                    .build()
                .build();
        Optional<TsResponse> response = service.send(hybrid);
        if(response.isPresent()) {
            for(TsResponseResult responseResult : response.get().getResponse_result()) {
                System.out.println("Message id: " + responseResult.getMessage_id());
            }
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }
}
```
