### Description
Returns account balance

### Method name
`TsMessageService#balance`

### Input parameters
None

### Output fields
```
.TsResponseWrapper<TsBalanceResponse>
├─ int response_code
├─ String response_status
└─ response_result
   └─ double balance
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
        Optional<TsResponseWrapper<TsBalanceResponse>> balanceOpt = service.balance();
        if (balanceOpt.isPresent()) {
            TsResponseWrapper<TsBalanceResponse> balance = balanceOpt.get();
            double amount = balance.getResponse_result().getBalance();
        } else {
            // TurboSMS HTTP API said 'brb' :(
        }
    }
}
```
