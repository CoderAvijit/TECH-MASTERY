# Testing in Spring Boot — Complete Guide

## Table of Contents
1. [Testing Pyramid and Strategy](#1-testing-pyramid-and-strategy)
2. [Unit Testing with JUnit 5](#2-unit-testing-with-junit-5)
3. [Mockito — Mocking and Stubbing](#3-mockito-mocking-and-stubbing)
4. [Spring Boot Test Slices](#4-spring-boot-test-slices)
5. [@SpringBootTest — Integration Tests](#5-springboottest-integration-tests)
6. [TestContainers — Real Database Tests](#6-testcontainers-real-database-tests)
7. [MockMvc — Controller Tests](#7-mockmvc-controller-tests)
8. [Security Testing](#8-security-testing)
9. [WireMock — External Service Mocking](#9-wiremock-external-service-mocking)
10. [Performance and Load Testing](#10-performance-and-load-testing)
11. [Test Data Builders](#11-test-data-builders)
12. [Common Mistakes](#12-common-mistakes)
13. [Version Evolution](#13-version-evolution)
14. [Best Practices](#14-best-practices)
15. [Interview Q&A](#15-interview-qa)

---

## 1. Testing Pyramid and Strategy

### 📖 Definition
The testing pyramid defines the ideal distribution of test types: many fast unit tests at the base, fewer integration tests in the middle, and minimal end-to-end tests at the top.

### 💡 Why it exists
Without a testing strategy, teams write only manual tests or heavy end-to-end tests — slow, brittle, expensive to maintain. The pyramid guides test investment: fast feedback (unit) catches logic bugs; integration tests catch wiring issues; E2E tests catch critical user flows.

### 🌍 Real-world analogy
Building a car: unit tests = checking each part (engine, brakes) individually in isolation; integration tests = checking that parts work together (engine + transmission); E2E = test-driving the whole car on a track.

### 🔍 Deep explanation

```
         /\
        /E2E\          5% — Slow, brittle, expensive
       /------\
      /  Integ  \      20% — SpringBootTest, Testcontainers
     /------------\
    /  Unit Tests  \   75% — JUnit, Mockito, fast
   /________________\
```

**Test types in Spring Boot:**
| Type | Annotation | Speed | DB | Spring Context |
|------|-----------|-------|-----|---------------|
| Unit | None | ⚡⚡⚡ | No | No |
| Service unit | `@ExtendWith(MockitoExtension)` | ⚡⚡⚡ | No | No |
| Repository slice | `@DataJpaTest` | ⚡⚡ | H2/Real | Partial |
| Controller slice | `@WebMvcTest` | ⚡⚡ | No | Partial |
| Integration | `@SpringBootTest` | ⚡ | Real/TC | Full |
| E2E | RestAssured/Selenium | 🐢 | Real | Full + infra |

---

## 2. Unit Testing with JUnit 5

### 📖 Definition
JUnit 5 (Jupiter) is the testing framework. Tests are methods annotated with `@Test`, organized in classes, run by a `TestEngine`.

### 🔍 Deep explanation

**JUnit 5 structure:**
```
JUnit 5 = JUnit Platform + JUnit Jupiter + JUnit Vintage
                                ↑
                    New annotation model (this is what you use)
```

**Core annotations:**
```java
@ExtendWith(MockitoExtension.class)  // JUnit 5 extension (replaces JUnit 4 @RunWith)
class OrderServiceTest {
    
    @BeforeAll
    static void globalSetup() {
        // Runs once before all tests in class — must be static
        // Use for expensive setup (DB connection, container start)
    }
    
    @BeforeEach
    void setUp() {
        // Runs before each test — most common setup location
    }
    
    @AfterEach
    void tearDown() {
        // Cleanup after each test
    }
    
    @AfterAll
    static void globalTeardown() {
        // Runs once after all tests
    }
    
    @Test
    @DisplayName("Should calculate order total correctly including tax")
    void calculateTotal_withTax_returnsCorrectAmount() { ... }
    
    @Test
    @Disabled("Pending business decision on discount logic")
    void applyDiscount_whenVIP_returnsDiscountedPrice() { ... }
    
    @Test
    @Timeout(value = 500, unit = TimeUnit.MILLISECONDS)
    void processOrder_shouldCompleteWithin500ms() { ... }
    
    @RepeatedTest(10)
    void randomOperation_shouldAlwaysSucceed() { ... }
}
```

**Assertions:**
```java
import static org.assertj.core.api.Assertions.*;  // AssertJ — more readable than JUnit assertions

@Test
void createOrder_validRequest_returnsOrder() {
    Order order = orderService.create(validRequest);
    
    // AssertJ fluent assertions
    assertThat(order).isNotNull();
    assertThat(order.getId()).isNotNull();
    assertThat(order.getStatus()).isEqualTo(OrderStatus.PENDING);
    assertThat(order.getTotal()).isEqualByComparingTo(BigDecimal.valueOf(99.99));
    assertThat(order.getLines()).hasSize(2);
    assertThat(order.getLines())
        .extracting("productId", "quantity")
        .containsExactlyInAnyOrder(
            tuple(PRODUCT_A_ID, 2),
            tuple(PRODUCT_B_ID, 1)
        );
}

@Test
void createOrder_outOfStock_throwsException() {
    // Given
    when(inventoryService.isAvailable(anyList())).thenReturn(false);
    
    // When + Then
    assertThatThrownBy(() -> orderService.create(validRequest))
        .isInstanceOf(OutOfStockException.class)
        .hasMessageContaining("Product out of stock")
        .satisfies(ex -> {
            assertThat(((OutOfStockException) ex).getProductIds())
                .containsExactly(PRODUCT_A_ID);
        });
}
```

**Parameterized tests:**
```java
@ParameterizedTest
@ValueSource(strings = {"", " ", "  "})
void isBlank_shouldReturnTrue(String input) {
    assertThat(StringUtils.isBlank(input)).isTrue();
}

@ParameterizedTest
@CsvSource({
    "10.00, 0.1, 1.00",
    "100.00, 0.2, 20.00",
    "0.00, 0.5, 0.00"
})
void calculateDiscount(String price, String rate, String expected) {
    BigDecimal result = discountService.calculate(
        new BigDecimal(price), new BigDecimal(rate));
    assertThat(result).isEqualByComparingTo(new BigDecimal(expected));
}

@ParameterizedTest
@MethodSource("orderStatusTransitions")
void validateStatusTransition(OrderStatus from, OrderStatus to, boolean valid) {
    assertThat(orderStateMachine.canTransition(from, to)).isEqualTo(valid);
}

static Stream<Arguments> orderStatusTransitions() {
    return Stream.of(
        arguments(PENDING, CONFIRMED, true),
        arguments(PENDING, CANCELLED, true),
        arguments(CONFIRMED, SHIPPED, true),
        arguments(SHIPPED, PENDING, false),  // can't go back
        arguments(DELIVERED, CANCELLED, false)
    );
}
```

---

## 3. Mockito — Mocking and Stubbing

### 📖 Definition
Mockito creates fake implementations (mocks) of dependencies, allowing you to test a class in isolation without its real dependencies.

### ❌ Bad code
```java
// ❌ Creating real service with real DB — not a unit test
class OrderServiceTest {
    OrderService service = new OrderService(
        new JpaOrderRepository(realDataSource),  // needs DB
        new StripePaymentService("real-api-key")  // calls external API
    );
}
```

### ✅ Good code

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    
    @Mock
    OrderRepository orderRepository;
    
    @Mock
    InventoryService inventoryService;
    
    @Mock
    PaymentService paymentService;
    
    @Mock
    EventPublisher eventPublisher;
    
    @InjectMocks  // creates OrderService, injects all @Mock fields
    OrderService orderService;
    
    @Captor
    ArgumentCaptor<Order> orderCaptor;
    
    @Captor
    ArgumentCaptor<OrderPlacedEvent> eventCaptor;
    
    @Test
    void placeOrder_validRequest_savesAndPublishesEvent() {
        // Given
        UUID productId = UUID.randomUUID();
        CreateOrderRequest request = new CreateOrderRequest(
            CUSTOMER_ID, List.of(new OrderLineRequest(productId, 2)));
        
        when(inventoryService.checkAndReserve(anyList())).thenReturn(true);
        when(orderRepository.save(any(Order.class)))
            .thenAnswer(inv -> {
                Order order = inv.getArgument(0);
                order.setId(UUID.randomUUID());
                return order;
            });
        
        // When
        Order result = orderService.placeOrder(request);
        
        // Then
        assertThat(result.getStatus()).isEqualTo(OrderStatus.CONFIRMED);
        
        verify(orderRepository).save(orderCaptor.capture());
        Order savedOrder = orderCaptor.getValue();
        assertThat(savedOrder.getLines()).hasSize(1);
        assertThat(savedOrder.getLines().get(0).getQuantity()).isEqualTo(2);
        
        verify(eventPublisher).publish(eventCaptor.capture());
        OrderPlacedEvent event = eventCaptor.getValue();
        assertThat(event.orderId()).isEqualTo(result.getId());
    }
    
    @Test
    void placeOrder_inventoryUnavailable_throwsException() {
        // Given
        when(inventoryService.checkAndReserve(anyList())).thenReturn(false);
        
        // When + Then
        assertThatThrownBy(() -> orderService.placeOrder(validRequest))
            .isInstanceOf(InsufficientInventoryException.class);
        
        verify(orderRepository, never()).save(any());
        verifyNoInteractions(paymentService, eventPublisher);
    }
}
```

**Advanced Mockito:**
```java
// Stubbing with multiple returns (first call, subsequent calls)
when(service.getData())
    .thenReturn(firstResult)
    .thenReturn(secondResult)
    .thenThrow(new ServiceException("failed"));

// Do-answer for void methods
doAnswer(invocation -> {
    List<String> list = invocation.getArgument(0);
    list.add("injected");
    return null;
}).when(service).processItems(anyList());

// Spy — wraps real object, overrides only specific methods
@Spy
OrderPricingEngine realPricingEngine;  // uses real implementation

// Override just one method:
doReturn(ZERO_DISCOUNT).when(realPricingEngine).calculateDiscount(any());

// Verify interaction order
InOrder inOrder = inOrder(inventoryService, orderRepository, eventPublisher);
inOrder.verify(inventoryService).checkAndReserve(anyList());
inOrder.verify(orderRepository).save(any());
inOrder.verify(eventPublisher).publish(any());

// Verify zero interactions
verifyNoMoreInteractions(eventPublisher);

// Strict stubbing (default in MockitoExtension) — fails if stubbing unused
// Use lenient() to suppress for stubs that may not be used:
lenient().when(service.mayNotBeCalled()).thenReturn("ok");
```

---

## 4. Spring Boot Test Slices

### 📖 Definition
Test slices load only the relevant portion of the Spring context (e.g., only web layer, or only JPA layer) — faster than `@SpringBootTest`.

### 🔍 Deep explanation

**@DataJpaTest:**
```java
@DataJpaTest
@ActiveProfiles("test")
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)  // use Testcontainers, not H2
class UserRepositoryTest {
    
    @Autowired
    UserRepository userRepository;
    
    @Autowired
    TestEntityManager entityManager;  // helper for test setup
    
    @Test
    void findByEmail_existingUser_returnsUser() {
        // Setup via TestEntityManager
        User user = entityManager.persistAndFlush(
            User.builder()
                .email("test@example.com")
                .passwordHash("$2a$12$...")
                .status(UserStatus.ACTIVE)
                .build()
        );
        
        // Test
        Optional<User> found = userRepository.findByEmail("test@example.com");
        
        assertThat(found).isPresent();
        assertThat(found.get().getId()).isEqualTo(user.getId());
    }
    
    @Test
    void findByStatus_paginated_returnsCorrectPage() {
        // Save 25 ACTIVE users
        IntStream.range(0, 25).forEach(i ->
            entityManager.persistAndFlush(createUser("user" + i + "@test.com", ACTIVE))
        );
        entityManager.persistAndFlush(createUser("inactive@test.com", INACTIVE));
        
        Page<User> page = userRepository.findByStatus(ACTIVE, PageRequest.of(0, 10));
        
        assertThat(page.getTotalElements()).isEqualTo(25);
        assertThat(page.getContent()).hasSize(10);
    }
}
```

**@WebMvcTest:**
```java
@WebMvcTest(OrderController.class)  // only loads web layer
@Import(SecurityConfig.class)       // import security config if needed
class OrderControllerTest {
    
    @Autowired
    MockMvc mockMvc;
    
    @MockBean  // @MockBean replaces @Mock — registers in Spring context
    OrderService orderService;
    
    @MockBean
    JwtService jwtService;
    
    @Autowired
    ObjectMapper objectMapper;
    
    @Test
    @WithMockUser(roles = "USER")
    void getOrder_exists_returns200() throws Exception {
        OrderResponse response = buildOrderResponse();
        when(orderService.getById(any())).thenReturn(response);
        
        mockMvc.perform(get("/api/v1/orders/{id}", UUID.randomUUID()))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(response.id().toString()))
            .andExpect(jsonPath("$.status").value("PENDING"));
    }
}
```

**@JsonTest:**
```java
@JsonTest
class OrderResponseSerializationTest {
    
    @Autowired
    JacksonTester<OrderResponse> json;
    
    @Test
    void serialize_orderResponse_correctJson() throws IOException {
        OrderResponse response = new OrderResponse(
            UUID.fromString("123e4567-e89b-12d3-a456-426614174000"),
            OrderStatus.PENDING,
            BigDecimal.valueOf(99.99),
            Instant.parse("2024-01-15T10:00:00Z")
        );
        
        assertThat(json.write(response))
            .hasJsonPath("$.id")
            .extractingJsonPathStringValue("$.id")
            .isEqualTo("123e4567-e89b-12d3-a456-426614174000");
        
        assertThat(json.write(response))
            .hasJsonPathStringValue("$.status", "PENDING");
        
        // Verify no null fields (if using NON_NULL Jackson config)
        assertThat(json.write(response)).doesNotHaveJsonPath("$.description");
    }
    
    @Test
    void deserialize_validJson_correctResponse() throws IOException {
        String jsonContent = """
            {"id": "123e4567-e89b-12d3-a456-426614174000", "status": "PENDING"}
            """;
        
        OrderResponse response = json.parseObject(jsonContent);
        assertThat(response.status()).isEqualTo(OrderStatus.PENDING);
    }
}
```

---

## 5. @SpringBootTest — Integration Tests

### 💻 Complete working code

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class OrderIntegrationTest {
    
    @Autowired
    TestRestTemplate restTemplate;
    
    @Autowired
    OrderRepository orderRepository;
    
    @Autowired
    UserRepository userRepository;
    
    @Autowired
    PasswordEncoder passwordEncoder;
    
    private String authToken;
    private UUID testUserId;
    
    @BeforeEach
    void setUp() {
        // Create test user
        AppUser user = userRepository.save(AppUser.builder()
            .email("test@example.com")
            .passwordHash(passwordEncoder.encode("Password123!"))
            .roles(Set.of(Role.USER))
            .build());
        testUserId = user.getId();
        
        // Login and get token
        LoginRequest loginRequest = new LoginRequest("test@example.com", "Password123!");
        ResponseEntity<AuthResponse> loginResponse = restTemplate.postForEntity(
            "/api/v1/auth/login", loginRequest, AuthResponse.class);
        authToken = loginResponse.getBody().accessToken();
    }
    
    @AfterEach
    void tearDown() {
        orderRepository.deleteAll();
        userRepository.deleteAll();
    }
    
    @Test
    void createOrder_validRequest_returns201WithLocation() {
        // Given
        CreateOrderRequest request = new CreateOrderRequest(
            List.of(new OrderLineRequest(PRODUCT_ID, 2)));
        
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(authToken);
        HttpEntity<CreateOrderRequest> entity = new HttpEntity<>(request, headers);
        
        // When
        ResponseEntity<OrderResponse> response = restTemplate.exchange(
            "/api/v1/orders",
            HttpMethod.POST,
            entity,
            OrderResponse.class
        );
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getHeaders().getLocation()).isNotNull();
        assertThat(response.getBody().status()).isEqualTo(OrderStatus.PENDING);
        
        // Verify in DB
        Optional<Order> savedOrder = orderRepository.findById(response.getBody().id());
        assertThat(savedOrder).isPresent();
        assertThat(savedOrder.get().getLines()).hasSize(1);
    }
    
    @Test
    void getOrder_unauthorized_returns401() {
        ResponseEntity<Object> response = restTemplate.getForEntity(
            "/api/v1/orders/" + UUID.randomUUID(), Object.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }
    
    @Test
    void createOrder_invalidRequest_returns400WithFieldErrors() {
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(authToken);
        
        // Empty lines list — invalid
        CreateOrderRequest invalid = new CreateOrderRequest(List.of());
        HttpEntity<CreateOrderRequest> entity = new HttpEntity<>(invalid, headers);
        
        ResponseEntity<ErrorResponse> response = restTemplate.exchange(
            "/api/v1/orders", HttpMethod.POST, entity, ErrorResponse.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.BAD_REQUEST);
        assertThat(response.getBody().fieldErrors()).isNotEmpty();
    }
}
```

---

## 6. TestContainers — Real Database Tests

### 📖 Definition
Testcontainers starts real Docker containers (PostgreSQL, Redis, Kafka) for tests, eliminating the H2 vs production DB discrepancy problem.

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>kafka</artifactId>
    <scope>test</scope>
</dependency>
```

```java
// Shared base class — one container for all tests (much faster)
@SpringBootTest
@ActiveProfiles("test")
@Testcontainers
public abstract class IntegrationTestBase {
    
    @Container
    @ServiceConnection  // Spring Boot 3.1+: auto-configures datasource from container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test")
        .withInitScript("db/init-test.sql");
    
    @Container
    @ServiceConnection
    static KafkaContainer kafka = new KafkaContainer(
        DockerImageName.parse("confluentinc/cp-kafka:7.6.0"));
    
    @Container
    @ServiceConnection(name = "redis")
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);
}

// Test class inheriting shared containers
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class ProductRepositoryIntegrationTest extends IntegrationTestBase {
    
    @Autowired
    ProductRepository productRepository;
    
    @Test
    void findByCategoryWithJsonbFilter_postgresSpecific_works() {
        // This test uses PostgreSQL-specific jsonb — would fail with H2!
        Product product = Product.builder()
            .name("Test Product")
            .metadata(Map.of("tags", List.of("java", "spring"), "version", 2))
            .build();
        productRepository.save(product);
        
        List<Product> found = productRepository.findByMetadataTag("spring");
        assertThat(found).hasSize(1);
    }
}
```

**Spring Boot 3.1+ `@ServiceConnection` replaces manual `@DynamicPropertySource`:**
```java
// Old way (before 3.1):
@DynamicPropertySource
static void props(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
}

// New way (3.1+):
@Container
@ServiceConnection
static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");
// Done! Spring auto-detects and configures.
```

---

## 7. MockMvc — Controller Tests

### 💻 Complete working code

```java
@WebMvcTest(ProductController.class)
class ProductControllerTest {
    
    @Autowired
    MockMvc mockMvc;
    
    @MockBean
    ProductService productService;
    
    @Autowired
    ObjectMapper objectMapper;
    
    @Test
    @WithMockUser(roles = "USER")
    void listProducts_defaultPagination_returns200() throws Exception {
        Page<ProductResponse> page = new PageImpl<>(
            List.of(buildProductResponse()),
            PageRequest.of(0, 20),
            1
        );
        when(productService.findAll(any(), any())).thenReturn(page);
        
        mockMvc.perform(get("/api/v1/products")
                .accept(MediaType.APPLICATION_JSON))
            .andDo(print())  // prints request/response in test output
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$.content").isArray())
            .andExpect(jsonPath("$.content", hasSize(1)))
            .andExpect(jsonPath("$.totalElements").value(1))
            .andExpect(jsonPath("$.content[0].name").value("Test Product"));
    }
    
    @Test
    @WithMockUser(roles = "ADMIN")
    void createProduct_validRequest_returns201() throws Exception {
        CreateProductRequest request = new CreateProductRequest("Product", BigDecimal.TEN, "CAT-1");
        ProductResponse response = buildProductResponse();
        
        when(productService.create(any())).thenReturn(response);
        
        mockMvc.perform(post("/api/v1/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(header().exists("Location"))
            .andExpect(jsonPath("$.id").isNotEmpty());
    }
    
    @Test
    @WithMockUser(roles = "USER")
    void createProduct_nonAdmin_returns403() throws Exception {
        mockMvc.perform(post("/api/v1/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{}"))
            .andExpect(status().isForbidden());
    }
    
    @Test
    @WithMockUser(roles = "ADMIN")
    void createProduct_invalidRequest_returns400WithFieldErrors() throws Exception {
        String invalidJson = """
            {"name": "", "price": -10}
            """;
        
        mockMvc.perform(post("/api/v1/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content(invalidJson))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.errorCode").value("VALIDATION_FAILED"))
            .andExpect(jsonPath("$.fieldErrors").isArray())
            .andExpect(jsonPath("$.fieldErrors[*].field", 
                containsInAnyOrder("name", "price")));
    }
    
    @Test
    void getProduct_notFound_returns404() throws Exception {
        when(productService.getById(any()))
            .thenThrow(new ResourceNotFoundException("Product", UUID.randomUUID()));
        
        mockMvc.perform(get("/api/v1/products/{id}", UUID.randomUUID()))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.errorCode").value("NOT_FOUND"));
    }
}
```

---

## 8. Security Testing

### 💻 Complete working code

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@ActiveProfiles("test")
class SecurityIntegrationTest extends IntegrationTestBase {
    
    @Autowired
    TestRestTemplate restTemplate;
    
    @Autowired
    JwtService jwtService;
    
    @Autowired
    UserRepository userRepository;
    
    @Test
    void protectedEndpoint_noToken_returns401() {
        ResponseEntity<Object> response = restTemplate.getForEntity(
            "/api/v1/orders", Object.class);
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }
    
    @Test
    void protectedEndpoint_expiredToken_returns401() {
        String expiredToken = createExpiredToken("user@test.com");
        
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(expiredToken);
        
        ResponseEntity<Object> response = restTemplate.exchange(
            "/api/v1/orders", HttpMethod.GET,
            new HttpEntity<>(headers), Object.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }
    
    @Test
    void adminEndpoint_regularUser_returns403() {
        AppUser user = createUserWithRole(Role.USER);
        String token = jwtService.generateAccessToken(user);
        
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(token);
        
        ResponseEntity<Object> response = restTemplate.exchange(
            "/api/v1/admin/users", HttpMethod.GET,
            new HttpEntity<>(headers), Object.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.FORBIDDEN);
    }
    
    // MockMvc with security
    @WebMvcTest
    @Import({SecurityConfig.class, JwtAuthenticationFilter.class})
    class ControllerSecurityTest {
        
        @Autowired MockMvc mockMvc;
        
        @Test
        @WithMockUser(username = "user@test.com", roles = "USER")
        void ownResource_canAccess() throws Exception {
            mockMvc.perform(get("/api/v1/users/me"))
                .andExpect(status().isOk());
        }
        
        @Test
        @WithMockUser(username = "user@test.com", roles = "USER")
        void otherUserResource_cannotAccess() throws Exception {
            mockMvc.perform(get("/api/v1/users/{id}", OTHER_USER_ID))
                .andExpect(status().isForbidden());
        }
    }
}
```

---

## 9. WireMock — External Service Mocking

### 📖 Definition
WireMock stubs HTTP endpoints, allowing integration tests to run without calling real external services (payment gateways, email services, partner APIs).

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-contract-wiremock</artifactId>
    <scope>test</scope>
</dependency>
```

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@AutoConfigureWireMock(port = 0)  // random port, sets spring.wiremock.server.port
class PaymentServiceIntegrationTest {
    
    @Autowired
    OrderService orderService;
    
    @Test
    void processOrder_paymentSucceeds_orderConfirmed() {
        // Stub external payment API
        stubFor(post(urlEqualTo("/api/payments"))
            .withHeader("Content-Type", equalTo("application/json"))
            .withRequestBody(matchingJsonPath("$.amount"))
            .willReturn(aResponse()
                .withStatus(200)
                .withHeader("Content-Type", "application/json")
                .withBody("""
                    {
                        "paymentId": "pay_12345",
                        "status": "APPROVED",
                        "transactionId": "txn_abc"
                    }
                    """)));
        
        Order result = orderService.processPayment(validOrder);
        
        assertThat(result.getStatus()).isEqualTo(OrderStatus.PAID);
        assertThat(result.getPaymentId()).isEqualTo("pay_12345");
        
        // Verify the stub was called
        verify(postRequestedFor(urlEqualTo("/api/payments"))
            .withRequestBody(matchingJsonPath("$.amount", equalTo("99.99"))));
    }
    
    @Test
    void processOrder_paymentServiceDown_throwsServiceException() {
        stubFor(post(urlEqualTo("/api/payments"))
            .willReturn(aResponse()
                .withStatus(503)
                .withFixedDelay(200)));  // simulate delay
        
        assertThatThrownBy(() -> orderService.processPayment(validOrder))
            .isInstanceOf(PaymentServiceException.class);
    }
    
    @Test
    void processOrder_networkTimeout_retriesAndEventuallySucceeds() {
        // First two calls timeout, third succeeds
        stubFor(post(urlEqualTo("/api/payments"))
            .inScenario("flaky-payment")
            .whenScenarioStateIs(STARTED)
            .willReturn(aResponse().withStatus(503))
            .willSetStateTo("SECOND_ATTEMPT"));
        
        stubFor(post(urlEqualTo("/api/payments"))
            .inScenario("flaky-payment")
            .whenScenarioStateIs("SECOND_ATTEMPT")
            .willReturn(aResponse()
                .withStatus(200)
                .withBody("{\"status\": \"APPROVED\"}")));
        
        Order result = orderService.processPayment(validOrder);
        assertThat(result.getStatus()).isEqualTo(OrderStatus.PAID);
    }
}
```

---

## 10. Performance and Load Testing

### 🔍 Deep explanation

**Microbenchmarks with JMH:**
```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Benchmark)
@Fork(value = 1, warmups = 1)
@Warmup(iterations = 3, time = 1)
@Measurement(iterations = 5, time = 1)
public class OrderPricingBenchmark {
    
    private OrderPricingEngine engine;
    private List<OrderLine> lines;
    
    @Setup
    public void setup() {
        engine = new OrderPricingEngine();
        lines = IntStream.range(0, 100)
            .mapToObj(i -> new OrderLine(UUID.randomUUID(), i + 1, BigDecimal.valueOf(10.0 + i)))
            .toList();
    }
    
    @Benchmark
    public BigDecimal calculateTotal() {
        return engine.calculateTotal(lines);
    }
}
```

**Spring Boot integration test timing assertions:**
```java
@Test
void listProducts_10000Records_respondsUnder200ms() throws Exception {
    // Pre-populate 10,000 products
    productRepository.saveAll(generateProducts(10000));
    
    long start = System.currentTimeMillis();
    mockMvc.perform(get("/api/v1/products?page=0&size=20"))
        .andExpect(status().isOk());
    long elapsed = System.currentTimeMillis() - start;
    
    assertThat(elapsed).isLessThan(200);
}
```

---

## 11. Test Data Builders

### 💻 Complete working code

```java
// Test data builder — fluent, readable test setup
public class OrderTestDataBuilder {
    
    private UUID id = UUID.randomUUID();
    private UUID customerId = UUID.randomUUID();
    private OrderStatus status = OrderStatus.PENDING;
    private List<OrderLine> lines = new ArrayList<>();
    private BigDecimal total = BigDecimal.valueOf(99.99);
    private Instant createdAt = Instant.now();
    
    public static OrderTestDataBuilder anOrder() {
        return new OrderTestDataBuilder();
    }
    
    public OrderTestDataBuilder withId(UUID id) {
        this.id = id; return this;
    }
    
    public OrderTestDataBuilder withCustomer(UUID customerId) {
        this.customerId = customerId; return this;
    }
    
    public OrderTestDataBuilder withStatus(OrderStatus status) {
        this.status = status; return this;
    }
    
    public OrderTestDataBuilder withLine(UUID productId, int qty, BigDecimal price) {
        lines.add(new OrderLine(UUID.randomUUID(), productId, qty, price));
        return this;
    }
    
    public OrderTestDataBuilder confirmed() {
        this.status = OrderStatus.CONFIRMED; return this;
    }
    
    public OrderTestDataBuilder cancelled() {
        this.status = OrderStatus.CANCELLED; return this;
    }
    
    public Order build() {
        Order order = new Order();
        order.setId(id);
        order.setCustomerId(customerId);
        order.setStatus(status);
        order.setLines(lines);
        order.setTotal(total);
        order.setCreatedAt(createdAt);
        return order;
    }
    
    public Order buildAndSave(OrderRepository repository) {
        return repository.save(build());
    }
}

// Usage in tests — readable and concise:
Order pendingOrder = anOrder()
    .withCustomer(CUSTOMER_ID)
    .withLine(PRODUCT_A, 2, BigDecimal.valueOf(49.99))
    .withLine(PRODUCT_B, 1, BigDecimal.valueOf(29.99))
    .build();

Order cancelledOrder = anOrder().cancelled().build();
Order confirmedOrder = anOrder().confirmed().withCustomer(CUSTOMER_ID).buildAndSave(repo);
```

---

## 12. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Testing implementation details | Tests break on refactoring | Test behavior/output, not private methods |
| Using H2 in-memory DB | H2 ≠ PostgreSQL — misses JSON, sequences, window functions | Use Testcontainers with real PostgreSQL |
| `@SpringBootTest` for everything | Loads entire context — slow | Use slices: `@DataJpaTest`, `@WebMvcTest` |
| `@Autowired` fields in tests | Hidden dependencies, order issues | Use constructor injection or `@MockBean`/`@SpyBean` |
| No `@Transactional` on `@DataJpaTest` | Data bleeds between tests | `@DataJpaTest` auto-wraps each test in transaction by default |
| Mocking too much | "Tests pass but production fails" | Integration test the real flow with Testcontainers |
| `Thread.sleep()` in tests | Flaky, slow | Use `Awaitility` for async assertions |
| Not resetting state between tests | Test order dependence — pass locally, fail in CI | `@AfterEach` cleanup or `@Transactional` rollback |
| Asserting implementation-specific SQL | Brittle tests | Assert business outcomes, not SQL text |
| Over-mocking framework code | Mocking `EntityManager`, `HttpServletRequest` | Use real Spring slices instead |

---

## 13. Version Evolution

| Version | Key Changes |
|---------|-------------|
| JUnit 4 | `@RunWith`, `@Rule`, `@Before`/`@After` |
| JUnit 5 (5.0, 2017) | `@ExtendWith`, `@BeforeEach`, parameterized tests rewrite |
| Spring Boot 2.x | `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest` stable |
| Spring Boot 3.0 | Jakarta EE 9, `@MockitoSettings` improvements |
| Spring Boot 3.1 | `@ServiceConnection` (Testcontainers), `@Testcontainers` integration |
| Spring Boot 3.2 | `MockMvcTester` (new fluent API), improved `RestClient` test support |
| Mockito 5.x | `MockitoExtension` strict stubbing default, final class mocking |
| Testcontainers 1.19 | Reusable containers, JUnit 5 `@Container` lifecycle improvements |

---

## 14. Best Practices

1. **Follow AAA pattern** — Arrange (setup), Act (call), Assert (verify) — one concept per test
2. **Descriptive test names** — `methodName_condition_expectedBehavior()` — readable as specification
3. **Test behavior, not implementation** — `assertThat(order.getStatus()).isEqualTo(CONFIRMED)`, not `verify(repo).save(any())`
4. **Use Testcontainers over H2** — Real PostgreSQL catches type mismatches, jsonb queries, sequence behavior
5. **Keep tests independent** — No shared mutable state; each test sets up its own data
6. **One logical assertion per test** — Multiple `assertThat()` on the same result is fine; testing unrelated things is not
7. **Use `@DataJpaTest` for repository tests** — Partial context, real DB, transactional rollback
8. **Use test data builders** — Fluent builders for complex entities prevent repetitive `new Entity(...)` in every test
9. **Awaitility for async tests** — `await().atMost(5, SECONDS).until(() -> eventProcessed)` instead of `Thread.sleep()`
10. **Test boundary conditions** — Empty collections, null inputs, max values, concurrent access scenarios

---

## 15. Interview Q&A

**Q1: What is the difference between `@Mock` and `@MockBean`?**

`@Mock` (Mockito) creates a mock object using Mockito only — no Spring context involved. Used in `@ExtendWith(MockitoExtension.class)` pure unit tests.

`@MockBean` (Spring Boot Test) creates a mock AND registers it in the Spring ApplicationContext, replacing any existing bean of the same type. Used in `@SpringBootTest` or `@WebMvcTest` where you need to mock a Spring bean but keep the full context running.

**Q2: What test slice annotations does Spring Boot provide and when to use each?**

| Annotation | Loads | Use for |
|-----------|-------|---------|
| `@DataJpaTest` | JPA, repositories, DB | Testing repository queries, entity mapping |
| `@WebMvcTest` | Controllers, security, MVC | Testing controller logic, request/response mapping |
| `@JsonTest` | Jackson | Testing serialization/deserialization |
| `@DataRedisTest` | Redis repositories | Redis operations |
| `@RestClientTest` | RestClient/RestTemplate | Testing HTTP client code |

**Q3: How do you test asynchronous code?**

Use `Awaitility`:
```java
await()
    .atMost(Duration.ofSeconds(5))
    .pollInterval(Duration.ofMillis(100))
    .untilAsserted(() -> {
        assertThat(eventRepository.count()).isEqualTo(1);
        Order order = orderRepository.findById(orderId).orElseThrow();
        assertThat(order.getStatus()).isEqualTo(OrderStatus.PROCESSED);
    });
```

For Kafka consumers, combine with `CountDownLatch` or `CompletableFuture` in a `@KafkaListener` test helper.

**Q4: What is test slicing and why is it important?**

Test slicing loads only the relevant portion of the Spring context. `@WebMvcTest` loads only the web layer (controllers, filters, converters) — not JPA repositories or service beans. This is 5-10x faster than `@SpringBootTest` and avoids needing a database for controller tests.

Without slicing: every test starts the entire context (data sources, Kafka consumers, scheduled tasks) — even if you're just testing JSON serialization.

**Q5: How do you prevent test data pollution between integration tests?**

1. **`@Transactional` on test class** — Spring rolls back transaction after each test (works for `@DataJpaTest`)
2. **`@AfterEach` cleanup** — `orderRepository.deleteAll()` — explicit, works everywhere  
3. **Testcontainers with per-class lifecycle** — `@Container` on static field = container reused; data is shared but tests clean up after themselves
4. **Database cleaner** — Use `DatabaseCleanerExtension` (JUnit 5 extension) that truncates all tables before each test
5. **Separate test DB per developer/CI run** — Prevents shared-state issues in parallel CI pipelines
