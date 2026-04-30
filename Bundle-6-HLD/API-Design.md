# API Design

---

## 1. RESTful API Design

### 📖 Definition
REST (Representational State Transfer) API design is the practice of designing HTTP APIs following principles of uniform interface, statelessness, resource-based URLs, and standard HTTP methods and status codes.

### 💡 Why it exists
Well-designed APIs are intuitive, predictable, and easy to integrate with. Poor API design forces consumers to learn idiosyncratic conventions, makes backwards compatibility difficult, and produces confusing error messages.

### 🌍 Real-world analogy
A well-designed REST API is like a well-organized IKEA store: products (resources) are organized by function, actions are standard (pick up, return, pay), the layout is consistent across all stores (uniform interface), and you don't need to know the stock room layout (stateless).

### 🔍 Deep explanation
**Richardson Maturity Model:**
- Level 0: Single endpoint, actions in body (`POST /orderService?action=place`)
- Level 1: Resources (`POST /orders`, `GET /orders/123`)
- Level 2: HTTP verbs + status codes (`GET`, `POST`, `PUT`, `PATCH`, `DELETE` with proper 200/201/204/404/409)
- Level 3: Hypermedia (HATEOAS) — responses include links to related actions

**HTTP method semantics:**
| Method | Idempotent | Safe | Use for |
|--------|-----------|------|---------|
| GET | ✓ | ✓ | Read resource(s) |
| POST | ✗ | ✗ | Create resource, trigger action |
| PUT | ✓ | ✗ | Full replacement |
| PATCH | ✗ | ✗ | Partial update |
| DELETE | ✓ | ✗ | Delete resource |

**Status codes (essential subset):**
| Code | Meaning | When to use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST that creates resource |
| 202 | Accepted | Async operation started |
| 204 | No Content | Successful DELETE; successful PUT/PATCH with no body |
| 400 | Bad Request | Validation failure, malformed JSON |
| 401 | Unauthorized | Authentication required/failed |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource, optimistic lock failure |
| 422 | Unprocessable | Validation passed but business logic failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unhandled exception |
| 503 | Service Unavailable | Circuit open, downstream down |

### ❌ Bad code
```
# Bad URLs — verbs in URL, inconsistent naming
POST /createOrder
GET /getOrderById?id=123
POST /order/cancel/123
POST /users/do-something

# Bad status codes
POST /orders → 200 OK  (should be 201 Created)
GET /orders/999 → 200 OK with body: {"error": "not found"} (should be 404)

# Bad error response
{"message": "error occurred"}  (no code, no detail, no help)
```

### ✅ Good code
```
# Good URLs — nouns, hierarchical, consistent
GET    /api/v1/orders              → list orders
POST   /api/v1/orders              → create order
GET    /api/v1/orders/{id}         → get one order
PUT    /api/v1/orders/{id}         → full replace
PATCH  /api/v1/orders/{id}         → partial update
DELETE /api/v1/orders/{id}         → delete
POST   /api/v1/orders/{id}/cancel  → action on resource (verb as sub-resource)

GET    /api/v1/customers/{id}/orders  → nested resource
```

### 💻 Complete working code

**Complete REST API design**
```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Tag(name = "Orders", description = "Order management API")
public class OrderController {

    private final OrderService orderService;
    private final OrderMapper mapper;

    // ─── List ──────────────────────────────────────────
    @GetMapping
    @Operation(summary = "List orders with filtering and pagination")
    public ResponseEntity<PageResponse<OrderResponse>> listOrders(
            @RequestParam(required = false) @ValidEnum OrderStatus status,
            @RequestParam(defaultValue = "0") @Min(0) int page,
            @RequestParam(defaultValue = "20") @Min(1) @Max(100) int size,
            @RequestParam(defaultValue = "placedAt") String sortBy,
            @RequestParam(defaultValue = "DESC") Sort.Direction direction) {

        Pageable pageable = PageRequest.of(page, size, Sort.by(direction, sortBy));
        Page<Order> orders = orderService.findAll(status, pageable);
        return ResponseEntity.ok(PageResponse.of(orders.map(mapper::toResponse)));
    }

    // ─── Get One ───────────────────────────────────────
    @GetMapping("/{id}")
    @Operation(summary = "Get order by ID")
    @ApiResponse(responseCode = "200", description = "Order found")
    @ApiResponse(responseCode = "404", description = "Order not found")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable UUID id) {
        Order order = orderService.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order", id));
        return ResponseEntity.ok(mapper.toResponse(order));
    }

    // ─── Create ────────────────────────────────────────
    @PostMapping
    @Operation(summary = "Place a new order")
    @ApiResponse(responseCode = "201", description = "Order created")
    @ApiResponse(responseCode = "400", description = "Invalid request")
    @ApiResponse(responseCode = "422", description = "Business rule violation")
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody PlaceOrderRequest request,
            UriComponentsBuilder ucb) {

        Order order = orderService.placeOrder(mapper.toCommand(request));
        URI location = ucb.path("/api/v1/orders/{id}").buildAndExpand(order.getId()).toUri();

        return ResponseEntity
            .created(location)  // 201 with Location header
            .body(mapper.toResponse(order));
    }

    // ─── Partial Update ────────────────────────────────
    @PatchMapping("/{id}")
    @Operation(summary = "Update order (partial)")
    public ResponseEntity<OrderResponse> patchOrder(
            @PathVariable UUID id,
            @Valid @RequestBody PatchOrderRequest request) {

        Order order = orderService.patch(id, request);
        return ResponseEntity.ok(mapper.toResponse(order));
    }

    // ─── Action as sub-resource ────────────────────────
    @PostMapping("/{id}/cancel")
    @Operation(summary = "Cancel an order")
    @ApiResponse(responseCode = "200", description = "Order cancelled")
    @ApiResponse(responseCode = "409", description = "Order cannot be cancelled in current status")
    public ResponseEntity<OrderResponse> cancelOrder(
            @PathVariable UUID id,
            @Valid @RequestBody CancelOrderRequest request) {

        Order order = orderService.cancel(id, request.reason());
        return ResponseEntity.ok(mapper.toResponse(order));
    }

    // ─── Delete ────────────────────────────────────────
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)  // 204
    public void deleteOrder(@PathVariable UUID id) {
        orderService.delete(id);
    }
}
```

**Standard error response**
```java
// RFC 7807 — Problem Details for HTTP APIs (industry standard)
@Data
@Builder
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ProblemDetail {
    String type;       // URI identifying error type
    String title;      // Human-readable summary
    int status;        // HTTP status code
    String detail;     // Specific description
    String instance;   // URI of specific occurrence
    Map<String, Object> extensions;  // additional properties
}

@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleNotFound(ResourceNotFoundException e) {
        return ResponseEntity.status(404).body(ProblemDetail.builder()
            .type("https://api.example.com/errors/not-found")
            .title("Resource Not Found")
            .status(404)
            .detail(e.getMessage())
            .build());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ProblemDetail> handleValidation(MethodArgumentNotValidException e) {
        Map<String, String> fieldErrors = e.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(FieldError::getField, FieldError::getDefaultMessage,
                (a, b) -> a));  // keep first error per field

        return ResponseEntity.badRequest().body(ProblemDetail.builder()
            .type("https://api.example.com/errors/validation-failed")
            .title("Validation Failed")
            .status(400)
            .detail("Request failed validation")
            .extensions(Map.of("fields", fieldErrors))
            .build());
    }

    @ExceptionHandler(BusinessRuleViolationException.class)
    public ResponseEntity<ProblemDetail> handleBusinessRule(BusinessRuleViolationException e) {
        return ResponseEntity.unprocessableEntity().body(ProblemDetail.builder()
            .type("https://api.example.com/errors/" + e.getErrorCode())
            .title(e.getTitle())
            .status(422)
            .detail(e.getMessage())
            .build());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> handleGeneric(Exception e, HttpServletRequest request) {
        String correlationId = request.getHeader("X-Request-ID");
        log.error("Unhandled exception [{}]", correlationId, e);
        return ResponseEntity.internalServerError().body(ProblemDetail.builder()
            .type("https://api.example.com/errors/internal-error")
            .title("Internal Server Error")
            .status(500)
            .detail("An unexpected error occurred. Reference: " + correlationId)
            .build());
    }
}
```

**Pagination response**
```java
@Builder
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean hasNext,
    boolean hasPrevious,
    String nextPageUrl,    // optional HATEOAS link
    String prevPageUrl
) {
    public static <T> PageResponse<T> of(Page<T> page) {
        return PageResponse.<T>builder()
            .content(page.getContent())
            .page(page.getNumber())
            .size(page.getSize())
            .totalElements(page.getTotalElements())
            .totalPages(page.getTotalPages())
            .hasNext(page.hasNext())
            .hasPrevious(page.hasPrevious())
            .build();
    }
}
```

### ⚠️ Common mistakes
- **Actions in URLs** — `/orders/create`, `/orders/cancel/123`; actions are HTTP methods, sub-resources are acceptable (`/orders/123/cancel`)
- **Wrong status codes** — 200 for created, 200 for not found with error in body, 500 for bad input
- **No versioning** — breaking changes in the same URL version; always version from day 1 (`/api/v1/`)
- **Inconsistent naming** — `customerId` in one endpoint, `customer_id` in another; pick one convention (camelCase or snake_case) and stick to it
- **Exposing DB IDs as integers** — sequential integers enable enumeration attacks; use UUIDs

### 🎯 Best practices
- Use nouns for resources, HTTP methods for actions
- Always version APIs from day 1: `/api/v1/`
- Return `Location` header on 201 Created
- Use RFC 7807 Problem Details for error responses
- Include request ID (`X-Request-ID`) in all responses for support debugging
- Keep responses consistent — same field names, same date format (ISO 8601) everywhere

### ❓ Interview Q&A
**Q: What's the difference between PUT and PATCH?**
A: PUT is idempotent full replacement — you send the entire resource representation; missing fields are set to null/default. PATCH is partial update — you send only the fields you want to change; other fields are unchanged. PUT is safer for deterministic operations (same request always produces same result). PATCH is more bandwidth-efficient for updating one field of a large resource. PATCH is not guaranteed idempotent (can use "increment by 5" semantics), while PUT always is.

---

## 2. API Versioning

### 📖 Definition
API versioning is the practice of maintaining multiple versions of an API simultaneously, allowing clients to upgrade to new versions at their own pace without breaking existing integrations.

### 💡 Why it exists
APIs evolve. Breaking changes (removing fields, changing data types, altering behavior) would break all existing clients simultaneously without versioning. Versioning enables gradual migration.

### 🔍 Deep explanation
**Versioning strategies:**
| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| URL path | `/api/v1/orders` | Obvious, cacheable, bookmarkable | URL changes; version in resource identifier |
| Query param | `/api/orders?v=1` | Simple | Easily forgotten, not RESTful |
| Header | `Accept: application/vnd.api.v1+json` | Purist REST | Hidden from URL, harder to test |
| Domain | `api-v2.example.com` | Complete isolation | DNS/routing complexity |

**Semantic versioning for APIs:**
- MAJOR: breaking changes (v1 → v2)
- MINOR: new features, backwards compatible (don't break clients)
- PATCH: bug fixes, no behavior change

**Backwards-compatible changes (non-breaking):**
- Adding new optional fields to responses
- Adding new optional query parameters
- Adding new endpoints
- Adding new enum values (client must handle unknown values!)

**Breaking changes (require new major version):**
- Removing fields from responses
- Changing field types
- Changing field semantics (same name, different meaning)
- Removing endpoints
- Changing required query parameters

### 💻 Complete working code

**URL path versioning (recommended)**
```java
// Version 1
@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 {
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponseV1> getOrder(@PathVariable UUID id) {
        // V1 response: customerName as string
        return ResponseEntity.ok(OrderResponseV1.builder()
            .id(order.getId())
            .customerName(customer.getFullName())  // V1: flat string
            .build());
    }
}

// Version 2 — new response structure
@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponseV2> getOrder(@PathVariable UUID id) {
        // V2 response: customer as nested object
        return ResponseEntity.ok(OrderResponseV2.builder()
            .id(order.getId())
            .customer(CustomerSummary.from(customer))  // V2: nested object
            .build());
    }
}

// Shared service layer — versioning only in API layer, not business logic
@Service
public class OrderService {
    public Order findById(UUID id) { ... }  // same for all versions
}
```

**Version lifecycle management**
```java
@RestController
@RequestMapping("/api/v1/orders")
@Deprecated  // signals V1 is deprecated
public class OrderControllerV1 {

    @GetMapping("/{id}")
    public ResponseEntity<OrderResponseV1> getOrder(@PathVariable UUID id) {
        return ResponseEntity.ok(mapper.toV1Response(orderService.findById(id)))
            .header("Deprecation", "true")
            .header("Sunset", "Sat, 01 Jan 2025 00:00:00 GMT")  // RFC 8594
            .header("Link", "</api/v2/orders/{id}>; rel=\"successor-version\"");
    }
}
```

**Header versioning**
```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping(value = "/{id}", headers = "API-Version=1")
    public ResponseEntity<OrderResponseV1> getOrderV1(@PathVariable UUID id) { ... }

    @GetMapping(value = "/{id}", headers = "API-Version=2")
    public ResponseEntity<OrderResponseV2> getOrderV2(@PathVariable UUID id) { ... }

    // Default to latest
    @GetMapping("/{id}")
    public ResponseEntity<OrderResponseV2> getOrderLatest(@PathVariable UUID id) { ... }
}
```

### ⚠️ Common mistakes
- **No versioning from day 1** — "we'll version when we need it" — you'll need it on your first breaking change, and by then it's too late to avoid breaking clients
- **Breaking changes in the same version** — removing a field in v1 without creating v2
- **Keeping deprecated versions forever** — communicate sunset dates; give 6-12 months notice; then decommission

### 🎯 Best practices
- Version from day 1, even before you have consumers (`/api/v1/`)
- Only create new major version for breaking changes
- Set `Deprecation` + `Sunset` headers on deprecated endpoints
- Run both versions in parallel for at least 6 months
- Monitor per-version traffic to know when clients have migrated

### ❓ Interview Q&A
**Q: How do you decide when to create a new API version?**
A: Create a new major version (v2) only for breaking changes: removing fields, changing field types or semantics, changing required parameters, or fundamentally different resource structure. Adding new optional fields, new endpoints, or new optional parameters doesn't require a new version — it's backwards compatible. The litmus test: "Would a client built against the current API break when this change is deployed?" If yes, it's a breaking change requiring a new version.
