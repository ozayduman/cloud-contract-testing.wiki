# Spring Cloud Contract Testing
## Work flow for book store scenario
1. Create a consumer project using [start.spring.io](https://start.spring.io) 
* name: BookstoreOrderConsumer
* group: com.bookstore
* artifact: bookstoreorderconsumer
* dependencies: web 
* click **generate** button
2. Write a failing consumer-side test
```
@SpringBootTest
@ExtendWith(SpringExtension.class)
@AutoConfigureMockMvc
class BookstoreOrderConsumerApplicationTests {

	@Autowired
	private MockMvc mockMvc;

	@Test
	public void orderBook() throws Exception {
		mockMvc.perform(
						post("/order-book")
								.contentType(APPLICATION_JSON)
								.content("{" +
										"\"bookId\": 1," +
										"\"bookName\": \"GODFATHER\"" +
										"}"
								))
				.andDo(print())
				.andExpect(status().isOk())
				.andExpect(content()
						.json("{" +
								"\"status\":\"ACCEPTED\"" +
								"}"))
				.andExpect(content().contentTypeCompatibleWith(APPLICATION_JSON));
	}

}
```
3. Run this test and see the assertion as 404 not found
4. Implement the required Controller, Service and DTOs as below:
* controller:
```
@RestController
public class BookStoreOrderController {

    @Autowired
    private final RestTemplate restTemplate;

    public BookStoreOrderController(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }


    @PostMapping(value = "/order-book", consumes = MediaType.APPLICATION_JSON_VALUE)
    public BuyBookResponse orderBook(@RequestBody BuyBookRequest buyBookRequest) throws IOException {

        GetAvailableBookResponse getAvailableBookResponse = restTemplate.postForObject("http://localhost:8080/get-available-book-count",
                              new GetAvailableBookRequest(buyBookRequest.getBookId()), GetAvailableBookResponse.class);
        if(getAvailableBookResponse.getCount()>0)
                return new BuyBookResponse(BuyBookResponse.Status.ACCEPTED);

        return new BuyBookResponse(BuyBookResponse.Status.REJECTED);

    }

}
```
* DTOs:
```
public class BuyBookRequest {
    private int bookId;
    private String bookName;

    public int getBookId() {
        return bookId;
    }

    public void setBookId(int bookId) {
        this.bookId = bookId;
    }

    public String getBookName() {
        return bookName;
    }

    public void setBookName(String bookName) {
        this.bookName = bookName;
    }
}
```
```
public class BuyBookResponse {

    public Status status;

    public BuyBookResponse(Status status) {
        this.status = status;
    }

    public Status getStatus() {
        return status;
    }

    public void setStatus(Status status) {
        this.status = status;
    }

    public enum Status{
        ACCEPTED,
        REJECTED
    }
}
```
```
public class GetAvailableBookRequest {

    private int bookId;

    public GetAvailableBookRequest(int bookId) {
        this.bookId=bookId;
    }

    public int getBookId() {
        return bookId;
    }

    public void setBookId(int bookId) {
        this.bookId = bookId;
    }
}
```
```
public class GetAvailableBookResponse {

    private int count;

    public GetAvailableBookResponse() {
        this.count = count;
    }
    public GetAvailableBookResponse(int count) {
        this.count = count;
    }

    public int getCount() {
        return count;
    }

    public void setCount(int count) {
        this.count = count;
    }
}
```
