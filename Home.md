# Spring Cloud Contract Testing
## Work flow for book store scenario
### **Section-1 :** Write a Failing Consumer-Side Test & Implement it
1. Create a consumer project using [start.spring.io](https://start.spring.io) 
* name: BookstoreOrderConsumer
* group: com.bookstore
* artifact: bookstoreorderconsumer
* dependencies: web 
* click **generate** button
2. Write a failing consumer-side test
```
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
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
* Define RestTemplate bean in the Application class as below:
```
@Bean
	public RestTemplate restTemplate(){
		return new RestTemplate();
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
5. Run the test again and see the assertion changed as Connection Refused error.
### **Section-2 :** Contract Creation Workflow
1. Create a provide project using [start.spring.io](https://start.spring.io) 
* name: BookStoreInventoryProvider
* group: com.bookstore
* artifact: bookstoreinventoryprovider
* dependencies: Web, Contract Verifier Dependencies (contract definition language ability to create stubs &
    ability to define contract verification tests)
* click **generate** button

2.  Create a <contract_named_consumer>.groovy file (resources/contracts/bookstoreorderconsumer/getAvailableBookCount.groovy file)
     * Spring Cloud Contract default looks for contracts under test resources contracts directory 
     * Declare expected request & response as below:
*
```
import org.springframework.cloud.contract.spec.Contract

Contract.make {
    request {
        method 'POST'
        url '/get-available-book-count'
        body """
        {
            "bookId" : 1
        }
        """
        headers {
            contentType applicationJson()
        }
    }
    response {
        status 200
        body """
        {
            "count" : 4 
        }
        """
        headers {
            contentType applicationJson()
        }
    }
}
```
3. Run clean install maven task with skipping tests to install stubs to local repository
* ./mvnw clean install -DskipTests (we don't care about the functionality on the provider side yet)
* when running without skipping tests we will get an error as below
```
[ERROR] Errors: 
[ERROR]   ApplicationTest.validate_<name of the contract>:<line number> » IllegalState
[INFO]
[ERROR] Tests run: 2, Failures: 0, Errors: 1, Skipped: 0
[INFO]
```
4. Analyze our stubs
### **Section-3 :** Switch back to our consumer
1. Add Spring Cloud Contract StubRunner dependency
    * dependency:
       ```
      <dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-contract-stub-runner</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring-cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
      ``` 
    * cloud version:
      ```

      <spring-cloud.version>2021.0.0</spring-cloud.version>

      ```

> Stub Runner makes the following: 
* Downloads stubs from repository
* Extracts stub mappings from JAR into the memory
* Starts WireMock
* Imports stub mappings into WireMock instance
* Test Executes
2. Use and configure the StubRunner in our tests
Add @AutoConfigureStubRunner annotation with the indicated fields below:
    * Provide ids of stubs to run
    * Maven group ID
    * Maven artifact ID
    * the version number
    * Classifier
    * Port to run stubs on
    * finally add workOffline = true attribure (Use local repository)
```
@AutoConfigureStubRunner(ids = {"com.bookstore:bookstoreinventoryprovider:+:stubs:8080"},
		stubsMode = StubRunnerProperties.StubsMode.LOCAL)
```
3. Fix failing test pass
### **Section-4 :** Switch Back to the Provider side
1. Use Spring Cloud Contract Verifier to generate contract verification tests
    * analyze contract verification tests
    * look at target/generated-test-sources/contracts...
2. Execute contract verification tests
3. Analyze test failures
4. Configure and create our base contract test class (for the skeleton code because it is lost when builds) all our contract tests base from the base class 
    * put BaseContractTest in test classes as below:
  ```
  <artifactId>spring-cloud-contract-maven-plugin</artifactId>
				<version>3.1.0</version>
				<extensions>true</extensions>
				<configuration>
					<testFramework>JUNIT5</testFramework>
		--->			<baseClassForTests>com.bookstore.bookstoreinventoryprovider.BaseContractTest</baseClassForTests>
				</configuration>
  
  ```
  ```
  public class BaseContractTest {

    @BeforeEach
    public  void setup(){
        final GetAvailableBookService getAvailableBookService = mock(GetAvailableBookService.class);
        when(getAvailableBookService.getAvailableBookCount(1)).thenReturn(new GetAvailableBookResponse(4));
        RestAssuredMockMvc.standaloneSetup(new GetAvailableBookController(getAvailableBookService));

    }

  }
  ```
    * mvn clean install to extend the test classes from the base class
5. Fix our failing contract test by defining Controller, Service and DTO classes as below:
```
@RestController
public class GetAvailableBookController{

    private final GetAvailableBookService getAvailableBookService;

    public GetAvailableBookController(GetAvailableBookService getAvailableBookService) {
        this.getAvailableBookService = getAvailableBookService;
    }

    @PostMapping("/get-available-book-count")
    public GetAvailableBookResponse getAvailableBookCount(@RequestBody GetAvailableBookRequest getAvailableBookRequest){

       GetAvailableBookResponse getAvailableBookResponse = getAvailableBookService.getAvailableBookCount(getAvailableBookRequest.getBookId());
       return getAvailableBookResponse;
    }
}
```
```
@Component
public class GetAvailableBookService {

    public GetAvailableBookResponse getAvailableBookCount(int bookId) {
        return new GetAvailableBookResponse(4);
    }
}
```
```
public class GetAvailableBookRequest {

    private int bookId;

    public GetAvailableBookRequest() {
    }

    public GetAvailableBookRequest(int bookId) {
        this.bookId = bookId;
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
***

On a side note, Contract Test only cares about the interservice communication,  so we do not implement service classes, we use mocks, stubs or fakes instead