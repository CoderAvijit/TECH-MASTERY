# SOAP Web Services with Spring Boot — Complete Guide

## Table of Contents
1. [What is SOAP](#1-what-is-soap)
2. [SOAP vs REST](#2-soap-vs-rest)
3. [WSDL and XSD](#3-wsdl-and-xsd)
4. [Spring-WS — SOAP Server](#4-spring-ws--soap-server)
5. [SOAP Client](#5-soap-client)
6. [WS-Security](#6-ws-security)
7. [Contract-First Development](#7-contract-first-development)
8. [Consuming Legacy SOAP Services](#8-consuming-legacy-soap-services)
9. [Common Mistakes](#9-common-mistakes)
10. [Best Practices](#10-best-practices)
11. [Interview Q&A](#11-interview-qa)

---

## 1. What is SOAP

### 📖 Definition
SOAP (Simple Object Access Protocol) is a messaging protocol that uses XML for message format and relies on HTTP, SMTP, or other protocols for message negotiation and transmission. It defines a strict contract via WSDL (Web Services Description Language).

### 💡 Why it exists
SOAP predates REST and was designed for enterprise integration in the late 1990s. It provides formal contracts, built-in error handling (SOAP faults), WS-Security for message-level encryption/signing, and WS-ReliableMessaging for guaranteed delivery — features REST APIs have no standardized equivalent for.

### 🌍 Real-world analogy
SOAP is like sending a certified legal letter. It has a specific envelope format, follows strict protocols, has a return receipt (acknowledgment), can be notarized (signed), and follows formal business contracts (WSDL). REST is like sending an email — simpler, faster, but less formal.

### 🔍 Deep explanation

**SOAP message structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:tns="http://example.com/orders">
  
  <soap:Header>
    <!-- Optional: authentication, correlation ID, transaction info -->
    <tns:RequestHeader>
      <tns:correlationId>abc-123-xyz</tns:correlationId>
      <tns:authToken>Bearer eyJ...</tns:authToken>
    </tns:RequestHeader>
  </soap:Header>
  
  <soap:Body>
    <!-- The actual request payload -->
    <tns:GetOrderRequest>
      <tns:orderId>ORD-2024-001</tns:orderId>
      <tns:customerId>CUST-456</tns:customerId>
    </tns:GetOrderRequest>
  </soap:Body>
  
</soap:Envelope>
```

**SOAP Fault (error response):**
```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <soap:Fault>
      <faultcode>soap:Client</faultcode>  <!-- Client error (bad request) -->
      <faultstring>Order not found: ORD-2024-001</faultstring>
      <detail>
        <errorCode>ORDER_NOT_FOUND</errorCode>
        <orderId>ORD-2024-001</orderId>
      </detail>
    </soap:Fault>
  </soap:Body>
</soap:Envelope>
```

---

## 2. SOAP vs REST

### 🔍 Deep explanation

| Aspect | SOAP | REST |
|--------|------|------|
| Protocol | XML over HTTP/SMTP/JMS | JSON/XML over HTTP |
| Contract | WSDL (formal, strict) | OpenAPI (informal, optional) |
| Message format | XML only | JSON, XML, binary |
| Error handling | Standardized SOAP Faults | HTTP status codes + body |
| Security | WS-Security (message-level) | HTTPS + OAuth2 (transport-level) |
| Transactions | WS-AtomicTransaction | None standardized |
| Reliable messaging | WS-ReliableMessaging | None standardized |
| State | Can be stateful | Stateless |
| Caching | Hard (all POST) | HTTP caching (GET, ETags) |
| Performance | Heavy (XML verbosity) | Lighter (especially JSON) |
| Use cases | Banking, healthcare, B2B EDI | Web APIs, mobile, microservices |

**When to use SOAP in 2024:**
- Integrating with legacy enterprise systems that expose SOAP APIs
- Financial/banking regulations requiring WS-Security (message signing)
- Guaranteed message delivery requirements (WS-ReliableMessaging)
- Formal contract requirements for B2B integrations

---

## 3. WSDL and XSD

### 📖 Definition
WSDL (Web Services Description Language) is an XML document describing a SOAP web service: what operations it provides, what messages it accepts/returns, and where it's hosted.

### 🔍 Deep explanation

**WSDL structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<wsdl:definitions xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
                  xmlns:tns="http://example.com/orders"
                  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                  targetNamespace="http://example.com/orders"
                  name="OrderService">

  <!-- 1. Types: Define the data structures (XSD) -->
  <wsdl:types>
    <xsd:schema targetNamespace="http://example.com/orders">
      
      <xsd:element name="GetOrderRequest">
        <xsd:complexType>
          <xsd:sequence>
            <xsd:element name="orderId" type="xsd:string"/>
          </xsd:sequence>
        </xsd:complexType>
      </xsd:element>
      
      <xsd:element name="GetOrderResponse">
        <xsd:complexType>
          <xsd:sequence>
            <xsd:element name="order" type="tns:Order"/>
          </xsd:sequence>
        </xsd:complexType>
      </xsd:element>
      
      <xsd:complexType name="Order">
        <xsd:sequence>
          <xsd:element name="orderId" type="xsd:string"/>
          <xsd:element name="status" type="xsd:string"/>
          <xsd:element name="total" type="xsd:decimal"/>
          <xsd:element name="createdAt" type="xsd:dateTime"/>
        </xsd:sequence>
      </xsd:complexType>
      
    </xsd:schema>
  </wsdl:types>

  <!-- 2. Messages: Request and response message definitions -->
  <wsdl:message name="GetOrderRequestMessage">
    <wsdl:part name="parameters" element="tns:GetOrderRequest"/>
  </wsdl:message>
  <wsdl:message name="GetOrderResponseMessage">
    <wsdl:part name="parameters" element="tns:GetOrderResponse"/>
  </wsdl:message>

  <!-- 3. PortType: Abstract interface (operations) -->
  <wsdl:portType name="OrderPortType">
    <wsdl:operation name="getOrder">
      <wsdl:input message="tns:GetOrderRequestMessage"/>
      <wsdl:output message="tns:GetOrderResponseMessage"/>
    </wsdl:operation>
  </wsdl:portType>

  <!-- 4. Binding: Concrete protocol details (SOAP binding) -->
  <wsdl:binding name="OrderSoapBinding" type="tns:OrderPortType">
    <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    <wsdl:operation name="getOrder">
      <soap:operation soapAction="http://example.com/orders/getOrder"/>
      <wsdl:input>
        <soap:body use="literal"/>
      </wsdl:input>
      <wsdl:output>
        <soap:body use="literal"/>
      </wsdl:output>
    </wsdl:operation>
  </wsdl:binding>

  <!-- 5. Service: Endpoint URL -->
  <wsdl:service name="OrderService">
    <wsdl:port name="OrderServicePort" binding="tns:OrderSoapBinding">
      <soap:address location="http://api.example.com/ws/orders"/>
    </wsdl:port>
  </wsdl:service>

</wsdl:definitions>
```

---

## 4. Spring-WS — SOAP Server

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web-services</artifactId>
</dependency>
<dependency>
    <groupId>wsdl4j</groupId>
    <artifactId>wsdl4j</artifactId>
</dependency>
```

**Place XSD in `src/main/resources/`:**
```xml
<!-- orders.xsd -->
<?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
            xmlns:tns="http://example.com/orders"
            targetNamespace="http://example.com/orders"
            elementFormDefault="qualified">

    <xsd:element name="getOrderRequest">
        <xsd:complexType>
            <xsd:sequence>
                <xsd:element name="orderId" type="xsd:string"/>
            </xsd:sequence>
        </xsd:complexType>
    </xsd:element>

    <xsd:element name="getOrderResponse">
        <xsd:complexType>
            <xsd:sequence>
                <xsd:element name="id" type="xsd:string"/>
                <xsd:element name="status" type="xsd:string"/>
                <xsd:element name="total" type="xsd:decimal"/>
            </xsd:sequence>
        </xsd:complexType>
    </xsd:element>

</xsd:schema>
```

**Configuration:**
```java
@EnableWs
@Configuration
public class WebServiceConfig extends WsConfigurerAdapter {

    @Bean
    public ServletRegistrationBean<MessageDispatcherServlet> messageDispatcherServlet(
        ApplicationContext context
    ) {
        MessageDispatcherServlet servlet = new MessageDispatcherServlet();
        servlet.setApplicationContext(context);
        servlet.setTransformWsdlLocations(true);
        return new ServletRegistrationBean<>(servlet, "/ws/*");
    }

    // Auto-generate WSDL from XSD
    @Bean(name = "orders")  // WSDL available at /ws/orders.wsdl
    public DefaultWsdl11Definition defaultWsdl11Definition(XsdSchema ordersSchema) {
        DefaultWsdl11Definition wsdl = new DefaultWsdl11Definition();
        wsdl.setPortTypeName("OrdersPort");
        wsdl.setLocationUri("/ws");
        wsdl.setTargetNamespace("http://example.com/orders");
        wsdl.setSchema(ordersSchema);
        return wsdl;
    }

    @Bean
    public XsdSchema ordersSchema() {
        return new SimpleXsdSchema(new ClassPathResource("orders.xsd"));
    }
}
```

**Endpoint (SOAP handler):**
```java
@Endpoint
@RequiredArgsConstructor
public class OrderEndpoint {

    private static final String NAMESPACE_URI = "http://example.com/orders";

    private final OrderService orderService;

    @PayloadRoot(namespace = NAMESPACE_URI, localPart = "getOrderRequest")
    @ResponsePayload
    public GetOrderResponse getOrder(@RequestPayload GetOrderRequest request) {
        Order order = orderService.findById(request.getOrderId())
            .orElseThrow(() -> new OrderNotFoundException(request.getOrderId()));

        GetOrderResponse response = new GetOrderResponse();
        response.setId(order.getId());
        response.setStatus(order.getStatus().toString());
        response.setTotal(order.getTotal());
        return response;
    }

    @PayloadRoot(namespace = NAMESPACE_URI, localPart = "createOrderRequest")
    @ResponsePayload
    public CreateOrderResponse createOrder(@RequestPayload CreateOrderRequest request) {
        Order order = orderService.create(request);

        CreateOrderResponse response = new CreateOrderResponse();
        response.setOrderId(order.getId());
        response.setStatus("CREATED");
        return response;
    }
}

// Custom SOAP fault for exceptions
@Component
public class OrderFaultResolver implements EndpointExceptionResolver {

    @Override
    public boolean resolveException(MessageContext context, Object endpoint, Exception ex) {
        if (ex instanceof OrderNotFoundException) {
            SaajSoapMessage response = (SaajSoapMessage) context.getResponse();
            SoapBody body = response.getSoapBody();
            body.addClientOrSenderFault(ex.getMessage(), Locale.ENGLISH);
            return true;
        }
        return false;
    }
}
```

**Generate Java classes from XSD (Maven):**
```xml
<plugin>
    <groupId>org.jvnet.jaxb2.maven2</groupId>
    <artifactId>maven-jaxb2-plugin</artifactId>
    <executions>
        <execution>
            <goals><goal>generate</goal></goals>
        </execution>
    </executions>
    <configuration>
        <schemaLanguage>WSDL</schemaLanguage>
        <generatePackage>com.example.soap.gen</generatePackage>
        <schemas>
            <schema>
                <fileset>
                    <directory>${basedir}/src/main/resources</directory>
                    <includes><include>*.xsd</include></includes>
                </fileset>
            </schema>
        </schemas>
    </configuration>
</plugin>
```

---

## 5. SOAP Client

### 💻 Complete working code

```java
// WebServiceTemplate-based client
@Service
public class LegacyOrderSoapClient {

    private final WebServiceTemplate webServiceTemplate;

    public LegacyOrderSoapClient(Jaxb2Marshaller marshaller) {
        this.webServiceTemplate = new WebServiceTemplate();
        webServiceTemplate.setMarshaller(marshaller);
        webServiceTemplate.setUnmarshaller(marshaller);
        webServiceTemplate.setDefaultUri("http://legacy-erp.example.com/ws");
    }

    @Bean
    public Jaxb2Marshaller marshaller() {
        Jaxb2Marshaller marshaller = new Jaxb2Marshaller();
        marshaller.setContextPath("com.example.soap.gen");  // package with JAXB classes
        return marshaller;
    }

    public GetOrderResponse getOrder(String orderId) {
        GetOrderRequest request = new GetOrderRequest();
        request.setOrderId(orderId);

        return (GetOrderResponse) webServiceTemplate.marshalSendAndReceive(
            "http://legacy-erp.example.com/ws/orders",
            request,
            message -> {
                // Add SOAP header
                SoapMessage soap = (SoapMessage) message;
                SoapHeader header = soap.getSoapHeader();
                StringSource headerSource = new StringSource("""
                    <tns:AuthHeader xmlns:tns="http://example.com/auth">
                        <tns:username>api-user</tns:username>
                        <tns:token>%s</tns:token>
                    </tns:AuthHeader>
                    """.formatted(getApiToken()));
                try {
                    Transformer transformer = TransformerFactory.newInstance().newTransformer();
                    transformer.transform(headerSource, header.getResult());
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            }
        );
    }
}
```

---

## 6. WS-Security

### 🔍 Deep explanation

```xml
<!-- Add WS-Security dependency -->
<dependency>
    <groupId>org.springframework.ws</groupId>
    <artifactId>spring-ws-security</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.wss4j</groupId>
    <artifactId>wss4j-ws-security-dom</artifactId>
</dependency>
```

```java
@Configuration
public class WsSecurityConfig extends WsConfigurerAdapter {

    // Server-side: validate UsernameToken from incoming requests
    @Bean
    public Wss4jSecurityInterceptor securityInterceptor() {
        Wss4jSecurityInterceptor interceptor = new Wss4jSecurityInterceptor();
        
        // Validate actions: UsernameToken authentication
        interceptor.setValidationActions("UsernameToken");
        
        // Username/password validation callback
        interceptor.setValidationCallbackHandler(request -> {
            if (request instanceof WSPasswordCallback callback) {
                if ("api-user".equals(callback.getIdentifier())) {
                    callback.setPassword("secret");  // in production: load from DB
                }
            }
        });
        
        // Also require message signing
        // interceptor.setValidationActions("Signature UsernameToken");
        // interceptor.setValidationSignatureCrypto(serverCrypto());
        
        return interceptor;
    }

    // Client-side: add UsernameToken to outgoing requests
    @Bean
    public Wss4jSecurityInterceptor clientSecurityInterceptor() {
        Wss4jSecurityInterceptor interceptor = new Wss4jSecurityInterceptor();
        interceptor.setSecurementActions("UsernameToken");
        interceptor.setSecurementUsername("api-user");
        interceptor.setSecurementPassword("secret");
        interceptor.setSecurementPasswordType("PasswordDigest");  // hashed, not plaintext
        return interceptor;
    }
    
    @Override
    public void addInterceptors(List<EndpointInterceptor> interceptors) {
        interceptors.add(securityInterceptor());
    }
}
```

---

## 7. Contract-First Development

### 🔍 Deep explanation

**Contract-first** (Spring-WS recommended approach):
1. Write XSD schema defining data types
2. Write/auto-generate WSDL from XSD
3. Generate Java classes from XSD using JAXB
4. Implement endpoint against generated classes

```
XSD → (WSDL auto-gen) → (JAXB code-gen) → Java classes → Endpoint implementation
```

**Benefits:**
- WSDL is the truth — schema changes require deliberate WSDL update
- Both client and server generated from same contract
- Schema validation automatic
- Interoperable with non-Java clients

**Contract-last** (code-first, avoid):
- Annotate Java classes with `@WebService`
- WSDL generated from Java — fragile, non-portable
- Java type changes silently break WSDL

---

## 8. Consuming Legacy SOAP Services

### 💻 Complete working code

```java
// Step 1: Get WSDL from legacy service
// http://legacy-service.example.com/ws/orders?wsdl

// Step 2: Generate client stubs from WSDL
// mvn wsimport -wsdlLocation http://legacy-service.example.com/ws/orders?wsdl

// Step 3: Wrap in Spring service with error handling
@Service
@RequiredArgsConstructor
@Slf4j
public class LegacyErpGateway {

    private final OrderServicePort orderServicePort;  // generated stub

    public Optional<LegacyOrder> getOrder(String orderId) {
        try {
            GetOrderRequest request = new GetOrderRequest();
            request.setOrderId(orderId);
            
            GetOrderResponse response = orderServicePort.getOrder(request);
            return Optional.of(mapToLegacyOrder(response));
            
        } catch (SOAPFaultException ex) {
            String faultCode = ex.getFault().getFaultCode();
            if ("Client.OrderNotFound".equals(faultCode)) {
                return Optional.empty();
            }
            log.error("SOAP fault from legacy ERP: code={}, message={}",
                faultCode, ex.getMessage());
            throw new LegacyIntegrationException("Legacy ERP error: " + ex.getMessage(), ex);
            
        } catch (WebServiceException ex) {
            log.error("Legacy ERP connection failed", ex);
            throw new ServiceUnavailableException("Legacy ERP unavailable");
        }
    }
    
    // Anti-corruption layer: translate legacy model to domain model
    private LegacyOrder mapToLegacyOrder(GetOrderResponse response) {
        return LegacyOrder.builder()
            .id(response.getOrderId())
            .status(OrderStatus.fromLegacyCode(response.getStatusCode()))
            .total(response.getTotalAmount())
            .build();
    }
}
```

---

## 9. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Code-first (contract-last) | WSDL generated from Java — breaks on refactoring | Always use contract-first with XSD |
| Ignoring SOAP Faults | Exception goes to generic 500 | Implement `EndpointExceptionResolver` for proper SOAP Faults |
| No WS-Security | Credentials in HTTP headers, not message-level | Use `Wss4jSecurityInterceptor` with `PasswordDigest` |
| Storing passwords in WSDL/config | Credentials in source control | Externalise to environment variables or Vault |
| No timeout on SOAP client | Hung requests block threads indefinitely | Set `connectTimeout` and `readTimeout` on `WebServiceTemplate` |
| Not validating incoming XML against XSD | Invalid requests reach business logic | Enable `PayloadValidatingInterceptor` |
| Using SOAP for new APIs | Unnecessary complexity | Use REST/gRPC for new APIs; SOAP only for legacy integration |

---

## 10. Best Practices

1. **Contract-first always** — XSD defines the contract; WSDL and Java classes are generated artifacts
2. **Schema validation** — Add `PayloadValidatingInterceptor` to reject malformed requests early
3. **Anti-corruption layer** — Never expose SOAP generated types in your domain; map at the boundary
4. **WS-Security for B2B** — Use `UsernameToken` with `PasswordDigest` minimum; use message signing for financial integrations
5. **Wrap SOAP exceptions** — Catch `SOAPFaultException` and `WebServiceException`; translate to domain exceptions
6. **Circuit breaker for legacy SOAP** — Legacy systems are often slow/unreliable; wrap with Resilience4j
7. **Versioning via namespace** — `http://example.com/orders/v1` vs `/v2` — namespace change = new contract
8. **Mock SOAP in tests** — Use `MockWebServiceServer` or WireMock with XML matchers for SOAP client tests

---

## 11. Interview Q&A

**Q1: What is the difference between SOAP and REST?**

SOAP is a messaging protocol with a strict XML format, formal contract (WSDL), and protocol-independent (HTTP, SMTP, JMS). REST is an architectural style using HTTP semantics (verbs, status codes), typically JSON, with no formal standard contract.

SOAP has standardized solutions for security (WS-Security), transactions (WS-AtomicTransaction), and reliable messaging (WS-ReliableMessaging). REST has no equivalents. REST is simpler, lighter, and better for web/mobile APIs. SOAP is used in enterprise integration, banking, and B2B where formal contracts and message-level security are required.

**Q2: What is WSDL and what does it contain?**

WSDL (Web Services Description Language) is an XML document describing a SOAP service. It contains:
- **Types**: XSD data type definitions
- **Messages**: Request and response message structures
- **PortType**: Abstract operations (like an interface)
- **Binding**: Concrete SOAP binding (document vs RPC style, HTTP transport)
- **Service**: Endpoint URL

WSDL is the machine-readable contract — clients can generate stubs automatically from WSDL.

**Q3: What is WS-Security and when would you use it?**

WS-Security adds security to SOAP messages at the message level (not transport level like HTTPS). Features:
- **UsernameToken**: Username/password in SOAP header (PasswordDigest for hashing)
- **XML Signature**: Digitally sign parts of the SOAP message — recipient can verify sender identity and message integrity
- **XML Encryption**: Encrypt message content — only intended recipient can read

Use when: transport-level security (HTTPS) is insufficient — e.g., message passes through intermediaries (ESB, transformation services) and must remain secure end-to-end, or when non-repudiation (proof of origin) is required for audit/legal purposes.

**Q4: How does Spring-WS implement contract-first development?**

1. Write XSD schema (`orders.xsd`) defining all request/response types
2. Spring-WS auto-generates WSDL from XSD via `DefaultWsdl11Definition` bean — available at `/ws/orders.wsdl`
3. JAXB2 Maven plugin generates Java classes from XSD at compile time
4. `@Endpoint` annotated class implements the operations using generated Java types
5. `@PayloadRoot` routes incoming XML elements to correct endpoint methods

The XSD is the single source of truth; both WSDL and Java classes are derived from it.
