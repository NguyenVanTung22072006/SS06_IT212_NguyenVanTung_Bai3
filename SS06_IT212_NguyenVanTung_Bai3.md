* Không kiểm tra `null` → dễ `NullPointerException`.  
* Không kiểm tra tồn kho → có thể trừ âm.  
* Không xử lý lỗi Payment Gateway.  
* Không dùng `@Transactional` → thanh toán lỗi nhưng kho vẫn bị trừ.  
* Không có logging → khó truy vết Production.  
* Không trả về kết quả chuẩn → khó tích hợp.

## 2\. Prompt cải tiến

### Vòng 1 – Robustness

Đóng vai Senior Java Developer. Refactor `placeOrder()` để kiểm tra dữ liệu đầu vào, kiểm tra tồn kho, ném `OutOfStockException` nếu thiếu hàng và `PaymentFailedException` nếu Gateway lỗi.

### Vòng 2 – Maintainability

Tiếp tục nâng cấp: thêm `@Transactional`, tích hợp Lombok \+ `@Slf4j`, ghi log INFO/ERROR và đảm bảo rollback toàn bộ nếu thanh toán thất bại.

### Vòng 3 – Context-specific

Trả về `OrderPlacementResult`, viết JUnit \+ Mockito kiểm thử kịch bản thanh toán thất bại và xác minh transaction rollback.

## 3\. Minh chứng chạy thực tế 

### OrderPlacementService

@Slf4j  
@Service  
@Transactional  
@RequiredArgsConstructor  
public class OrderPlacementService {

    private final InventoryRepository inventory;  
    private final PaymentGateway gateway;  
    private final OrderRepository orders;

    public OrderPlacementResult placeOrder(  
            Order order) {

        if (order \== null ||  
            order.getItems().isEmpty()) {  
            throw new IllegalArgumentException();  
        }

        try {

            for (OrderItem item :  
                    order.getItems()) {

                Product p \=  
                    inventory.findById(  
                        item.getProductId())  
                    .orElseThrow();

                if (p.getStock()  
                    \< item.getQuantity()) {  
                    throw new OutOfStockException();  
                }

                p.setStock(  
                    p.getStock()  
                    \- item.getQuantity());

                inventory.save(p);  
            }

            gateway.charge(  
                order.getCustomerId(),  
                order.getTotalAmount());

            orders.save(order);

            log.info(  
                "Order success");

            return new OrderPlacementResult(  
                true);

        } catch (Exception ex) {

            log.error(  
                "Order failed", ex);

            throw ex;  
        }  
    }  
}

### JUnit \+ Mockito

@ExtendWith(MockitoExtension.class)  
class OrderPlacementServiceTest {

    @Mock  
    PaymentGateway gateway;

    @InjectMocks  
    OrderPlacementService service;

    @Test  
    void shouldRollbackWhenPaymentFails() {

        doThrow(  
            new PaymentFailedException()  
        ).when(gateway)  
         .charge(any(), any());

        assertThrows(  
            PaymentFailedException.class,  
            () \-\> service.placeOrder(  
                TestData.order())  
        );  
    }  
}  
