# REST APIs with Spring Boot — Complete Guide

## Table of Contents
1. [What is REST](#1-what-is-rest)
2. [REST Constraints and Maturity Model](#2-rest-constraints-and-maturity-model)
3. [Spring MVC Controller Deep Dive](#3-spring-mvc-controller-deep-dive)
4. [Request Mapping and Path Variables](#4-request-mapping-and-path-variables)
5. [Request/Response Bodies and Validation](#5-requestresponse-bodies-and-validation)
6. [Exception Handling](#6-exception-handling)
7. [HATEOAS and Hypermedia](#7-hateoas-and-hypermedia)
8. [API Versioning](#8-api-versioning)
9. [Pagination and Filtering](#9-pagination-and-filtering)
10. [Content Negotiation](#10-content-negotiation)
11. [API Documentation with OpenAPI](#11-api-documentation-with-openapi)
12. [HTTP Client — RestClient and WebClient](#12-http-client-restclient-and-webclient)
13. [Common Mistakes](#13-common-mistakes)
14. [Version Evolution](#14-version-evolution)
15. [Best Practices](#15-best-practices)
16. [Interview Q&A](#16-interview-qa)

---

## 1. What is REST

### 📖 Definition
REST (Representational State Transfer) is an architectural style for distributed hypermedia systems, introduced by Roy Fielding in his 2000 PhD dissertation. It defines constraints for how web services should be designed to achieve scalability, simplicity, and interoperability.

### 💡 Why it exists
Before REST, distributed systems used SOAP (verbose XML, heavy contracts) or custom RPC protocols (tight coupling). REST leverages the already-proven HTTP protocol and its semantics (verbs, status codes, headers), making APIs predictable, cacheable, and uniformly accessible.

### 🌍 Real-world analogy
REST is like a standard library book system. Every library (server) follows the same rules: you request a book (resource) by its catalog number (URL), you can borrow (GET), return (PUT), add a note (POST), or withdraw (DELETE). The rules are the same regardless of which library (server) you visit.

### 🔍 Deep explanation

**HTTP verbs and their semantics:**
| Verb | Safe | Idempotent | Use |
|------|------|------------|-----|
| GET | ✅ | ✅ | Retrieve resource |
| HEAD | ✅ | ✅ | GET without body (check existence/headers) |
| OPTIONS | ✅ | ✅ | Discover allowed methods |
| PUT | ❌ | ✅ | Replace entire resource |
| PATCH | ❌ | ❌ | Partial update |
| POST | ❌ | ❌ | Create resource, trigger action |
| DELETE | ❌ | ✅ | Remove resource |

**Safe** = no side effects on server state
**Idempotent** = same result regardless of how many times called

---

## 2. REST Constraints and Maturity Model

### 🔍 Deep explanation

**Richardson Maturity Model:**
```
Level 0 — The Swamp of POX
  POST /orderService {"action": "getOrders", "customerId": "123"}
  One endpoint, action in body — not REST at all

Level 1 — Resources
  POST /orders/find {"customerId": "123"}
  Multiple URIs, still wrong verbs

Level 2 — HTTP Verbs (most APIs are here)
  GET /customers/123/orders
  POST /orders
  PUT /orders/456
  DELETE /orders/456
  Correct HTTP methods + status codes

Level 3 — Hypermedia Controls (HATEOAS)
  GET /orders/123
  {
    "id": 123, "status": "PENDING",
    "_links": {
      "self": {"href": "/orders/123"},
      "cancel": {"href": "/orders/123/cancel", "method": "POST"},
      "payment": {"href": "/orders/123/payment"}
    }
  }
  Client discovers actions from response — server drives state transitions
```

**Six REST constraints:**
1. **Client-Server** — UI and data storage are separated; evolve independently
2. **Stateless** — No client state on server; each request contains all context
3. **Cacheable** — Responses must declare cacheability (Cache-Control header)
4. **Uniform Interface** — Resource identification, manipulation through representations, self-descriptive messages, HATEOAS
5. **Layered System** — Client can't tell if it's talking to origin server or intermediary (load balancer, CDN)
6. **Code on Demand** (optional) — Server can extend client by sending executable code (JavaScript)

---

## 3. Spring MVC Controller Deep Dive

### 📖 Definition
`@RestController` combines `@Controller` + `@ResponseBody`, returning JSON/XML from methods instead of view names.

### 🔍 Deep explanation

**Controller vs RestController:**
```java
@Controller  // returns view names (MVC, Thymeleaf)
public class WebController {
    @GetMapping("/home")
    public String home(Model model) {
        model.addAttribute("user", userService.getCurrentUser());
        return "home";  // → resolves to home.html template
    }
}

@RestController  // returns data (REST API, serialized to JSON/XML)
public class ApiController {
    @GetMapping("/api/users")
    public List<UserDto> getUsers() {
        return userService.getAllUsers();  // → serialized to JSON
    }
}
```

**Spring MVC request processing pipeline:**
```
HTTP Request
     │
     ▼
DispatcherServlet
     │
     ├── HandlerMapping (finds the right controller method)
     │     └── RequestMappingHandlerMapping — @RequestMapping based
     │
     ├── HandlerAdapter (invokes the method)
     │     └── RequestMappingHandlerAdapter
     │           ├── HandlerMethodArgumentResolver (resolves @RequestBody, @PathVariable, etc.)
     │           └── HandlerMethodReturnValueHandler (handles ResponseEntity, @ResponseBody)
     │
     ├── MessageConverter (serializes/deserializes JSON/XML)
     │     └── MappingJackson2HttpMessageConverter (Jackson)
     │
     └── ExceptionResolver (handles exceptions → HTTP responses)
           └── @ExceptionHandler / @ControllerAdvice
```

**ResponseEntity for full HTTP control:**
```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Slf4j
public class OrderController {
    
    private final OrderService orderService;
    
    // Explicit ResponseEntity — full control over status, headers, body
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable UUID id) {
        OrderResponse order = orderService.getById(id);
        return ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(60, TimeUnit.SECONDS))
            .eTag(String.valueOf(order.version()))  // conditional GET support
            .body(order);
    }
    
    // 201 Created with Location header
    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
        @Valid @RequestBody CreateOrderRequest request,
        UriComponentsBuilder uriBuilder
    ) {
        OrderResponse created = orderService.create(request);
        URI location = uriBuilder
            .path("/api/v1/orders/{id}")
            .buildAndExpand(created.id())
            .toUri();
        return ResponseEntity.created(location).body(created);
    }
    
    // 204 No Content
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteOrder(@PathVariable UUID id) {
        orderService.delete(id);
    }
    
    // Conditional update with ETag
    @PutMapping("/{id}")
    public ResponseEntity<OrderResponse> updateOrder(
        @PathVariable UUID id,
        @Valid @RequestBody UpdateOrderRequest request,
        @RequestHeader(value = "If-Match", required = false) String ifMatch
    ) {
        if (ifMatch != null) {
            OrderResponse current = orderService.getById(id);
            if (!current.version().toString().equals(ifMatch.replace("\"", ""))) {
                return ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build();
            }
        }
        return ResponseEntity.ok(orderService.update(id, request));
    }
}
```

---

## 4. Request Mapping and Path Variables

### 🔍 Deep explanation

```java
// Path variables — part of URI path
@GetMapping("/users/{userId}/orders/{orderId}")
public OrderResponse getOrder(
    @PathVariable UUID userId,
    @PathVariable("orderId") UUID id  // explicit name when param name differs
) { ... }

// Query parameters — ?page=0&size=20&sort=createdAt,desc
@GetMapping("/orders")
public Page<OrderResponse> listOrders(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size,
    @RequestParam(required = false) OrderStatus status,
    @RequestParam(required = false) String search
) { ... }

// Multiple values: ?tag=java&tag=spring
@GetMapping("/articles")
public List<Article> getByTags(@RequestParam List<String> tag) { ... }

// Matrix variables: /products;color=red;size=L
@GetMapping("/products/{id}")
public Product getProduct(
    @PathVariable String id,
    @MatrixVariable String color,
    @MatrixVariable(required = false) String size
) { ... }

// Request headers
@GetMapping("/protected")
public String getProtected(
    @RequestHeader("X-API-Key") String apiKey,
    @RequestHeader(value = "Accept-Language", defaultValue = "en") String lang
) { ... }

// Consuming and producing — content type constraints
@PostMapping(
    value = "/upload",
    consumes = MediaType.MULTIPART_FORM_DATA_VALUE,
    produces = MediaType.APPLICATION_JSON_VALUE
)
public FileUploadResponse upload(@RequestPart("file") MultipartFile file,
                                  @RequestPart("metadata") FileMetadata metadata) { ... }
```

---

## 5. Request/Response Bodies and Validation

### 📖 Definition
`@RequestBody` deserializes the HTTP request body into a Java object. `@Valid` triggers Bean Validation. Custom validators enforce business rules.

### ❌ Bad code
```java
@PostMapping("/users")
public User createUser(@RequestBody Map<String, Object> body) {
    // ❌ Untyped map — no validation, no type safety
    String email = (String) body.get("email");
    // no null check, no format validation, ClassCastException risk
    return userService.create(email, ...);
}
```

### ✅ Good code

```java
// Request DTO with validation
public record CreateUserRequest(
    @NotBlank @Email String email,
    @NotBlank @Size(min = 8, max = 100) String password,
    @NotBlank @Size(min = 2, max = 100) String firstName,
    @Size(max = 100) String lastName,
    @Valid @NotNull AddressRequest address
) {}

public record AddressRequest(
    @NotBlank String street,
    @NotBlank String city,
    @NotBlank @Pattern(regexp = "\\d{5}(-\\d{4})?", message = "Invalid ZIP code") String zipCode,
    @NotBlank @Size(min = 2, max = 2) String countryCode
) {}

// Response DTO
public record UserResponse(
    UUID id,
    String email,
    String firstName,
    String lastName,
    UserStatus status,
    Instant createdAt
) {
    static UserResponse from(User user) {
        return new UserResponse(
            user.getId(), user.getEmail(), user.getFirstName(),
            user.getLastName(), user.getStatus(), user.getCreatedAt()
        );
    }
}

// Controller
@PostMapping("/users")
public ResponseEntity<UserResponse> createUser(
    @Valid @RequestBody CreateUserRequest request,
    UriComponentsBuilder uriBuilder
) {
    UserResponse user = userService.create(request);
    return ResponseEntity.created(
        uriBuilder.path("/api/v1/users/{id}").buildAndExpand(user.id()).toUri()
    ).body(user);
}
```

### 💻 Custom validator

```java
// Annotation
@Documented
@Constraint(validatedBy = UniqueEmailValidator.class)
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface UniqueEmail {
    String message() default "Email already exists";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator
@Component
@RequiredArgsConstructor
public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    
    private final UserRepository userRepository;
    
    @Override
    public boolean isValid(String email, ConstraintValidatorContext context) {
        if (email == null) return true;  // let @NotNull handle null
        return !userRepository.existsByEmail(email.toLowerCase());
    }
}

// Usage
public record CreateUserRequest(
    @NotBlank @Email @UniqueEmail String email,
    ...
) {}
```

---

## 6. Exception Handling

### 💻 Complete working code

```java
// Domain exceptions
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resourceType, Object id) {
        super(resourceType + " not found with id: " + id);
    }
}

public class ConflictException extends RuntimeException {
    public ConflictException(String message) { super(message); }
}

public class BusinessRuleException extends RuntimeException {
    private final String errorCode;
    public BusinessRuleException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
    public String getErrorCode() { return errorCode; }
}

// Error response structure
public record ErrorResponse(
    String errorCode,
    String message,
    Instant timestamp,
    String path,
    List<FieldError> fieldErrors
) {
    record FieldError(String field, String message) {}
}

// Global exception handler
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(ResourceNotFoundException ex, HttpServletRequest req) {
        return new ErrorResponse("NOT_FOUND", ex.getMessage(), Instant.now(),
            req.getRequestURI(), null);
    }
    
    @ExceptionHandler(ConflictException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public ErrorResponse handleConflict(ConflictException ex, HttpServletRequest req) {
        return new ErrorResponse("CONFLICT", ex.getMessage(), Instant.now(),
            req.getRequestURI(), null);
    }
    
    @ExceptionHandler(BusinessRuleException.class)
    @ResponseStatus(HttpStatus.UNPROCESSABLE_ENTITY)
    public ErrorResponse handleBusinessRule(BusinessRuleException ex, HttpServletRequest req) {
        return new ErrorResponse(ex.getErrorCode(), ex.getMessage(), Instant.now(),
            req.getRequestURI(), null);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleValidation(MethodArgumentNotValidException ex,
                                           HttpServletRequest req) {
        List<ErrorResponse.FieldError> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(fe -> new ErrorResponse.FieldError(fe.getField(), fe.getDefaultMessage()))
            .toList();
        
        return new ErrorResponse("VALIDATION_FAILED", "Request validation failed",
            Instant.now(), req.getRequestURI(), fieldErrors);
    }
    
    @ExceptionHandler(ConstraintViolationException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleConstraintViolation(ConstraintViolationException ex,
                                                    HttpServletRequest req) {
        List<ErrorResponse.FieldError> fieldErrors = ex.getConstraintViolations()
            .stream()
            .map(cv -> new ErrorResponse.FieldError(
                cv.getPropertyPath().toString(), cv.getMessage()))
            .toList();
        
        return new ErrorResponse("VALIDATION_FAILED", "Constraint violation",
            Instant.now(), req.getRequestURI(), fieldErrors);
    }
    
    @ExceptionHandler(AccessDeniedException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public ErrorResponse handleAccessDenied(AccessDeniedException ex, HttpServletRequest req) {
        return new ErrorResponse("FORBIDDEN", "Access denied", Instant.now(),
            req.getRequestURI(), null);
    }
    
    @ExceptionHandler(HttpMessageNotReadableException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleMalformedJson(HttpMessageNotReadableException ex,
                                              HttpServletRequest req) {
        return new ErrorResponse("MALFORMED_REQUEST", "Request body is not valid JSON",
            Instant.now(), req.getRequestURI(), null);
    }
    
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneric(Exception ex, HttpServletRequest req) {
        log.error("Unhandled exception for request {}: {}", req.getRequestURI(), ex.getMessage(), ex);
        // ⚠️ Never expose stack trace or internal details to client
        return new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred",
            Instant.now(), req.getRequestURI(), null);
    }
}
```

---

## 7. HATEOAS and Hypermedia

### 📖 Definition
HATEOAS (Hypermedia as the Engine of Application State) — responses include links to related resources and available actions, allowing clients to navigate the API without hardcoded URLs.

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

```java
// Resource representation with links
public class OrderModel extends RepresentationModel<OrderModel> {
    private UUID id;
    private OrderStatus status;
    private BigDecimal total;
    // ... other fields
}

// Controller with HATEOAS links
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
public class OrderHateoasController {
    
    private final OrderService orderService;
    private final OrderModelAssembler assembler;
    
    @GetMapping("/{id}")
    public EntityModel<OrderResponse> getOrder(@PathVariable UUID id) {
        OrderResponse order = orderService.getById(id);
        
        EntityModel<OrderResponse> model = EntityModel.of(order);
        model.add(linkTo(methodOn(OrderHateoasController.class).getOrder(id)).withSelfRel());
        model.add(linkTo(methodOn(CustomerController.class).getCustomer(order.customerId())).withRel("customer"));
        
        if (order.status() == OrderStatus.PENDING) {
            model.add(linkTo(methodOn(OrderHateoasController.class).cancelOrder(id)).withRel("cancel"));
            model.add(linkTo(methodOn(OrderHateoasController.class).payOrder(id, null)).withRel("pay"));
        }
        
        return model;
    }
    
    @GetMapping
    public CollectionModel<EntityModel<OrderResponse>> listOrders() {
        List<EntityModel<OrderResponse>> orders = orderService.getAll()
            .stream()
            .map(assembler::toModel)
            .toList();
        
        return CollectionModel.of(orders,
            linkTo(methodOn(OrderHateoasController.class).listOrders()).withSelfRel());
    }
}

// Reusable assembler
@Component
public class OrderModelAssembler implements RepresentationModelAssembler<OrderResponse, EntityModel<OrderResponse>> {
    
    @Override
    public EntityModel<OrderResponse> toModel(OrderResponse order) {
        EntityModel<OrderResponse> model = EntityModel.of(order,
            linkTo(methodOn(OrderHateoasController.class).getOrder(order.id())).withSelfRel(),
            linkTo(methodOn(OrderHateoasController.class).listOrders()).withRel("orders"));
        
        if (order.status() == OrderStatus.PENDING) {
            model.add(Link.of("/api/v1/orders/" + order.id() + "/cancel")
                .withRel("cancel").withType("POST"));
        }
        return model;
    }
}
```

**Response example:**
```json
{
  "id": "abc-123",
  "status": "PENDING",
  "total": 99.99,
  "_links": {
    "self": { "href": "/api/v1/orders/abc-123" },
    "customer": { "href": "/api/v1/customers/xyz-456" },
    "cancel": { "href": "/api/v1/orders/abc-123/cancel", "type": "POST" },
    "pay": { "href": "/api/v1/orders/abc-123/payment" },
    "orders": { "href": "/api/v1/orders" }
  }
}
```

---

## 8. API Versioning

### 📖 Definition
API versioning allows evolving the API without breaking existing clients. Spring supports URL versioning, header versioning, and content-type versioning.

### 🔍 Deep explanation

**Strategy comparison:**

| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| URL path | `/api/v1/users` | Simple, cache-friendly | Breaks REST "same resource = same URL" |
| Query param | `/api/users?v=1` | Simple | Ugly, cache-hostile |
| Header | `API-Version: 1` | Clean URLs | Less visible, harder to test |
| Content-type | `Accept: application/vnd.myapp.v1+json` | REST-correct | Complex |

**URL versioning (most common):**
```java
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 {
    @GetMapping("/{id}")
    public UserResponseV1 getUser(@PathVariable UUID id) {
        return userService.getUserV1(id);
    }
}

@RestController
@RequestMapping("/api/v2/users")
public class UserControllerV2 {
    @GetMapping("/{id}")
    public UserResponseV2 getUser(@PathVariable UUID id) {
        return userService.getUserV2(id);  // new fields, different structure
    }
}
```

**Header versioning:**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping(value = "/{id}", headers = "API-Version=1")
    public UserResponseV1 getUserV1(@PathVariable UUID id) { ... }
    
    @GetMapping(value = "/{id}", headers = "API-Version=2")
    public UserResponseV2 getUserV2(@PathVariable UUID id) { ... }
}
```

**Content-type versioning:**
```java
@GetMapping(
    value = "/{id}",
    produces = "application/vnd.myapp.v1+json"
)
public UserResponseV1 getUserV1(@PathVariable UUID id) { ... }

@GetMapping(
    value = "/{id}",
    produces = "application/vnd.myapp.v2+json"
)
public UserResponseV2 getUserV2(@PathVariable UUID id) { ... }
```

---

## 9. Pagination and Filtering

### 💻 Complete working code

```java
// Pageable from URL: GET /api/v1/products?page=0&size=20&sort=price,asc&sort=name,desc
@GetMapping
public ResponseEntity<PageResponse<ProductResponse>> listProducts(
    @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC)
    Pageable pageable,
    
    @RequestParam(required = false) String search,
    @RequestParam(required = false) UUID categoryId,
    @RequestParam(required = false) BigDecimal minPrice,
    @RequestParam(required = false) BigDecimal maxPrice,
    @RequestParam(required = false) Boolean inStock
) {
    ProductFilter filter = new ProductFilter(search, categoryId, minPrice, maxPrice, inStock);
    Page<ProductResponse> page = productService.findAll(filter, pageable);
    
    return ResponseEntity.ok()
        .header("X-Total-Count", String.valueOf(page.getTotalElements()))
        .body(PageResponse.of(page));
}

// Consistent page response wrapper
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean first,
    boolean last
) {
    public static <T> PageResponse<T> of(Page<T> page) {
        return new PageResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isFirst(),
            page.isLast()
        );
    }
}

// Prevent large page sizes
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {
    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        PageableHandlerMethodArgumentResolver resolver = new PageableHandlerMethodArgumentResolver();
        resolver.setMaxPageSize(100);  // prevent fetching 10,000 items
        resolver.setFallbackPageable(PageRequest.of(0, 20));
        resolvers.add(resolver);
    }
}
```

---

## 10. Content Negotiation

### 🔍 Deep explanation

```java
// Controller that returns JSON or XML based on Accept header
@GetMapping(value = "/users/{id}", produces = {
    MediaType.APPLICATION_JSON_VALUE,
    MediaType.APPLICATION_XML_VALUE
})
public UserResponse getUser(@PathVariable UUID id) {
    return userService.getById(id);
}

// application.yml — Jackson XML
// Requires jackson-dataformat-xml dependency
```

```xml
<dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-xml</artifactId>
</dependency>
```

```java
// Jackson configuration
@Configuration
public class JacksonConfig {
    
    @Bean
    ObjectMapper objectMapper() {
        return JsonMapper.builder()
            .addModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
            .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
            .serializationInclusion(JsonInclude.Include.NON_NULL)  // exclude null fields
            .propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE)
            .build();
    }
}

// Custom serializer/deserializer
public class MoneySerializer extends JsonSerializer<Money> {
    @Override
    public void serialize(Money value, JsonGenerator gen, SerializerProvider provider)
        throws IOException {
        gen.writeStartObject();
        gen.writeNumberField("amount", value.amount());
        gen.writeStringField("currency", value.currency().getCurrencyCode());
        gen.writeEndObject();
    }
}

@JsonSerialize(using = MoneySerializer.class)
@JsonDeserialize(using = MoneyDeserializer.class)
public record Money(BigDecimal amount, Currency currency) {}
```

---

## 11. API Documentation with OpenAPI

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    OpenAPI openAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("Order Management API")
                .description("REST API for managing orders and customers")
                .version("v1.0.0")
                .contact(new Contact().name("Backend Team").email("backend@example.com")))
            .addSecurityItem(new SecurityRequirement().addList("Bearer Auth"))
            .components(new Components()
                .addSecuritySchemes("Bearer Auth", new SecurityScheme()
                    .name("Bearer Auth")
                    .type(SecurityScheme.Type.HTTP)
                    .scheme("bearer")
                    .bearerFormat("JWT")));
    }
}

@RestController
@RequestMapping("/api/v1/orders")
@Tag(name = "Orders", description = "Order management endpoints")
public class OrderController {
    
    @Operation(
        summary = "Get order by ID",
        description = "Returns full order details including lines and customer",
        responses = {
            @ApiResponse(responseCode = "200", description = "Order found",
                content = @Content(schema = @Schema(implementation = OrderResponse.class))),
            @ApiResponse(responseCode = "404", description = "Order not found",
                content = @Content(schema = @Schema(implementation = ErrorResponse.class))),
            @ApiResponse(responseCode = "401", description = "Unauthorized")
        }
    )
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> getOrder(
        @Parameter(description = "Order UUID", required = true) @PathVariable UUID id
    ) { ... }
    
    @Operation(summary = "Create a new order")
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ResponseEntity<OrderResponse> createOrder(
        @io.swagger.v3.oas.annotations.parameters.RequestBody(
            description = "Order creation request",
            required = true,
            content = @Content(schema = @Schema(implementation = CreateOrderRequest.class)))
        @Valid @RequestBody CreateOrderRequest request
    ) { ... }
}
```

```yaml
# application.yml
springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html
    display-request-duration: true
    groups-order: DESC
    operationsSorter: method
  show-actuator: false  # don't expose actuator in Swagger
```

---

## 12. HTTP Client — RestClient and WebClient

### 📖 Definition
Spring 6.1+ introduces `RestClient` (synchronous, fluent API replacing `RestTemplate`). `WebClient` is the reactive alternative for non-blocking HTTP calls.

### 💻 Complete working code

**RestClient (Spring 6.1+):**
```java
@Configuration
public class RestClientConfig {
    
    @Bean
    RestClient paymentServiceClient() {
        return RestClient.builder()
            .baseUrl("https://payment.example.com/api")
            .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
            .defaultHeader("X-API-Version", "2")
            .requestInterceptor((request, body, execution) -> {
                request.getHeaders().set("X-Request-Id", UUID.randomUUID().toString());
                return execution.execute(request, body);
            })
            .build();
    }
}

@Service
@RequiredArgsConstructor
public class PaymentService {
    
    private final RestClient paymentServiceClient;
    
    public PaymentResult processPayment(PaymentRequest request) {
        try {
            return paymentServiceClient.post()
                .uri("/payments")
                .body(request)
                .retrieve()
                .onStatus(HttpStatusCode::is4xxClientError, (req, res) -> {
                    throw new PaymentException("Payment rejected: " + res.getStatusCode());
                })
                .onStatus(HttpStatusCode::is5xxServerError, (req, res) -> {
                    throw new ServiceUnavailableException("Payment service unavailable");
                })
                .body(PaymentResult.class);
        } catch (RestClientException ex) {
            throw new PaymentException("Payment service call failed: " + ex.getMessage(), ex);
        }
    }
    
    public Optional<PaymentResult> getPayment(String paymentId) {
        try {
            return Optional.ofNullable(
                paymentServiceClient.get()
                    .uri("/payments/{id}", paymentId)
                    .retrieve()
                    .body(PaymentResult.class)
            );
        } catch (HttpClientErrorException.NotFound ex) {
            return Optional.empty();
        }
    }
}
```

**WebClient (reactive):**
```java
@Service
@RequiredArgsConstructor
public class ReactiveExternalService {
    
    private final WebClient webClient;
    
    public Mono<ProductCatalog> getCatalog(String categoryId) {
        return webClient.get()
            .uri("/catalog/{category}", categoryId)
            .retrieve()
            .onStatus(HttpStatus::is4xxClientError,
                res -> res.bodyToMono(ErrorResponse.class)
                    .flatMap(err -> Mono.error(new ClientException(err.message()))))
            .bodyToMono(ProductCatalog.class)
            .timeout(Duration.ofSeconds(5))
            .retryWhen(Retry.fixedDelay(3, Duration.ofMillis(500))
                .filter(ex -> ex instanceof ServiceUnavailableException));
    }
    
    public Flux<Product> streamProducts() {
        return webClient.get()
            .uri("/products/stream")
            .accept(MediaType.TEXT_EVENT_STREAM)
            .retrieve()
            .bodyToFlux(Product.class);
    }
}
```

---

## 13. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Using `GET` for state-changing operations | Not idempotent/safe; cached by browsers/CDNs | Use `POST`/`PUT`/`DELETE` for mutations |
| Returning `200` for errors | Clients must parse body to detect failure | Use proper HTTP status codes |
| Exposing entities directly in response | Leaks DB structure, causes LazyInitializationException | Always map to DTOs |
| No pagination on collection endpoints | Returns all records — OOM or timeout at scale | Always paginate; default size + max cap |
| Swallowing exceptions and returning `null` | Client gets `200 null`, no idea what happened | Propagate exceptions to global handler |
| Mutable request objects (no `final`) | Thread safety issues if reused | Use records for request/response DTOs |
| `500` for business rule violations | Confusing — implies server error | Use `422 Unprocessable Entity` or `409 Conflict` |
| Not documenting `400` error response format | Clients don't know how to parse errors | Document `ErrorResponse` in OpenAPI |
| Inconsistent error response structure | Each controller returns different error format | One `@RestControllerAdvice` for all |
| Logging full request/response including passwords | Credential exposure in logs | Mask sensitive fields in logging filter |

---

## 14. Version Evolution

| Version | Key Changes |
|---------|-------------|
| Spring 3.x | `@RestController` introduced (3.4), `ResponseEntity` |
| Spring 4.x | `@CrossOrigin`, `@RequestBody` JSON support improved |
| Spring 5.0 | `WebClient` (reactive), `@GetMapping` etc. shorthand annotations |
| Spring 5.3 | `@RestControllerAdvice` improvements |
| Spring 6.0 | Jakarta EE 9 namespace, `HttpExchange` declarative clients |
| Spring 6.1 | `RestClient` (replaces `RestTemplate`), `@HttpExchange` matured |
| Spring Boot 3.0 | AOT compilation support, virtual threads preview |
| Spring Boot 3.2 | `@HttpExchange` for declarative REST clients, virtual threads stable |
| Spring Boot 3.3 | `CRaC` for fast startup, improved observability |

---

## 15. Best Practices

1. **Consistent error response format** — One `ErrorResponse` record used by all exception handlers; documented in OpenAPI
2. **Always paginate collections** — Cap `maxPageSize`; return `X-Total-Count` header; never unbounded queries
3. **Use DTOs, never entities** — Controllers return `@Record`-based DTOs; entities stay in service/repository layer
4. **Return `201 Created` with `Location` header** — POST creates should include the URL of the new resource
5. **Use `204 No Content` for DELETE and no-body PUT/PATCH** — Communicate absence of body explicitly
6. **Validate early** — `@Valid` on `@RequestBody`; custom validators for business rules at API boundary
7. **Version your API from day one** — Even v1 in URL; easier than adding versioning later when clients are integrated
8. **API documentation as code** — `springdoc-openapi` annotations keep docs in sync with implementation
9. **Idempotency keys for POST** — For operations like payment processing, accept `Idempotency-Key` header; cache result to prevent duplicate charges
10. **Request IDs for tracing** — Generate or pass through `X-Request-ID`; include in error responses and logs for distributed tracing

---

## 16. Interview Q&A

**Q1: What is the difference between PUT and PATCH?**

`PUT` replaces the entire resource — you send the complete new state. If a field is missing, it's set to null/default. `PATCH` applies a partial update — only the fields in the request body are changed. 

`PUT` is idempotent: multiple identical PUTs produce the same result. `PATCH` is not necessarily idempotent (a PATCH that appends to a list produces different results on repeated calls). In practice: use PUT for full replacement (settings pages), PATCH for partial updates (updating just a user's email).

**Q2: When should you return each HTTP status code?**

| Situation | Status Code |
|-----------|-------------|
| Successful GET/PUT/PATCH | 200 OK |
| Resource created | 201 Created + Location header |
| Successful DELETE or async accepted | 204 No Content |
| Invalid input / validation failure | 400 Bad Request |
| Not authenticated (no or invalid token) | 401 Unauthorized |
| Authenticated but insufficient permissions | 403 Forbidden |
| Resource not found | 404 Not Found |
| Business rule violation / unprocessable state | 422 Unprocessable Entity |
| Concurrent update conflict | 409 Conflict |
| Internal error | 500 Internal Server Error |
| Dependency unavailable | 503 Service Unavailable |

**Q3: How does `@RestControllerAdvice` work internally?**

`@RestControllerAdvice` is a specialization of `@ControllerAdvice` (which is a `@Component` with `@Aspect`-like capabilities). Spring's `ExceptionHandlerExceptionResolver` scans all `@ControllerAdvice` beans for `@ExceptionHandler` methods. When an exception propagates out of a controller, the resolver finds the best matching handler method (by exception type specificity) and invokes it. The return value is treated as a `@ResponseBody` (serialized to JSON/XML) rather than a view name.

**Q4: How do you handle optimistic concurrency in REST APIs?**

Use ETags and conditional requests:
1. GET `/orders/123` → response includes `ETag: "5"` (version number)
2. Client sends update: `PUT /orders/123` with `If-Match: "5"` header
3. Server checks: if current version ≠ 5, return `412 Precondition Failed`
4. If version matches, apply update, return new ETag: `"6"`

This prevents lost updates: if another client updated the order between step 1 and step 2, the version will have changed and your update is rejected with a clear error.

**Q5: What's the difference between `@RequestParam` and `@PathVariable`?**

`@PathVariable` extracts values from the URI path: `/orders/{id}` → `@PathVariable UUID id`. It's part of the resource identifier — used to identify which specific resource.

`@RequestParam` extracts from the query string: `/orders?status=PENDING&page=0` → `@RequestParam OrderStatus status`. Used for filtering, sorting, pagination — optional modifiers on the query, not part of resource identity.

Rule of thumb: if removing it changes which resource you're talking about → `@PathVariable`. If removing it changes how you're querying the resource → `@RequestParam`.
