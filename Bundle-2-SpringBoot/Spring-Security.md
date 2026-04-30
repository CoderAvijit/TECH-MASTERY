# Spring Security — Complete Guide (Spring Security 5.x → 6.x)

## Table of Contents
1. [What is Spring Security](#1-what-is-spring-security)
2. [Security Fundamentals](#2-security-fundamentals)
3. [Authentication Architecture](#3-authentication-architecture)
4. [Authorization Architecture](#4-authorization-architecture)
5. [SecurityFilterChain Configuration](#5-securityfilterchain-configuration)
6. [JWT Authentication](#6-jwt-authentication)
7. [OAuth2 and OpenID Connect](#7-oauth2-and-openid-connect)
8. [Method-Level Security](#8-method-level-security)
9. [CSRF, CORS, and Session Management](#9-csrf-cors-and-session-management)
10. [Password Encoding](#10-password-encoding)
11. [Testing Security](#11-testing-security)
12. [Common Mistakes](#12-common-mistakes)
13. [Version Evolution](#13-version-evolution)
14. [Best Practices](#14-best-practices)
15. [Interview Q&A](#15-interview-qa)

---

## 1. What is Spring Security

### 📖 Definition
Spring Security is a powerful, highly customizable authentication and access-control framework for Java applications. It is the de-facto standard for securing Spring-based applications, providing comprehensive security services for Java EE-based enterprise software applications.

### 💡 Why it exists
Before Spring Security, every application team had to implement their own security layer — writing custom servlet filters, managing sessions, hashing passwords, preventing CSRF attacks — all error-prone, inconsistent, and often insecure. Spring Security provides a battle-tested, pluggable security infrastructure so teams don't reinvent the wheel.

### 🌍 Real-world analogy
Think of Spring Security as a multi-layered building security system:
- **Reception desk** = Authentication filter (verifies identity)
- **Access card reader** = Authorization check (verifies permissions)
- **Security guard** = Servlet filter chain (intercepts every entry)
- **CCTV + logs** = Audit/logging
- **Fire exits with alarms** = CSRF/XSS protection

Every person entering must show ID (authenticate), and the card reader checks if they're allowed in specific rooms (authorize).

### 🔍 Deep explanation

Spring Security integrates with the Servlet API through a chain of `Filter` implementations registered as a single Spring-managed `FilterChainProxy`. This proxy delegates to one or more `SecurityFilterChain` instances, each matching a specific URL pattern.

**Core security concepts:**
- **Principal** — The currently authenticated user (or system)
- **Authentication** — The process of verifying identity
- **Authorization** — The process of granting or denying access
- **SecurityContext** — Thread-local holder for authentication state
- **GrantedAuthority** — A permission granted to a principal (ROLE_ADMIN, READ_ORDERS)

**Spring Security Filter Chain (ordered):**
```
ChannelProcessingFilter
SecurityContextPersistenceFilter     ← loads SecurityContext from store
UsernamePasswordAuthenticationFilter ← form login
BasicAuthenticationFilter            ← HTTP Basic
BearerTokenAuthenticationFilter      ← JWT/OAuth2
RememberMeAuthenticationFilter
AnonymousAuthenticationFilter        ← sets anonymous if no auth
SessionManagementFilter
ExceptionTranslationFilter           ← converts exceptions to HTTP responses
FilterSecurityInterceptor            ← final authorization decision
```

---

## 2. Security Fundamentals

### 📖 Definition
The building blocks: `SecurityContextHolder`, `Authentication`, `UserDetails`, `GrantedAuthority`, and `AuthenticationManager`.

### 🔍 Deep explanation

**SecurityContextHolder:**
```java
// How Spring Security stores authentication state
SecurityContextHolder.setStrategyName(
    SecurityContextHolder.MODE_INHERITABLETHREADLOCAL // passes to child threads
);

// Getting the current user anywhere in your code
Authentication auth = SecurityContextHolder
    .getContext()
    .getAuthentication();

String username = auth.getName();
Collection<? extends GrantedAuthority> roles = auth.getAuthorities();
```

**UserDetails contract:**
```java
public interface UserDetails extends Serializable {
    String getUsername();
    String getPassword();
    Collection<? extends GrantedAuthority> getAuthorities();
    boolean isAccountNonExpired();
    boolean isAccountNonLocked();
    boolean isCredentialsNonExpired();
    boolean isEnabled();
}
```

**Custom UserDetails implementation:**
```java
@Entity
@Table(name = "users")
public class AppUser implements UserDetails {
    
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(nullable = false)
    private String passwordHash;
    
    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(name = "user_roles")
    @Enumerated(EnumType.STRING)
    private Set<Role> roles = new HashSet<>();
    
    private boolean enabled = true;
    private boolean accountNonLocked = true;
    
    @Override
    public String getUsername() { return email; }
    
    @Override
    public String getPassword() { return passwordHash; }
    
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return roles.stream()
            .map(role -> new SimpleGrantedAuthority("ROLE_" + role.name()))
            .collect(Collectors.toSet());
    }
    
    @Override public boolean isAccountNonExpired() { return true; }
    @Override public boolean isAccountNonLocked() { return accountNonLocked; }
    @Override public boolean isCredentialsNonExpired() { return true; }
    @Override public boolean isEnabled() { return enabled; }
}

public enum Role { USER, ADMIN, MODERATOR }
```

**UserDetailsService:**
```java
@Service
@RequiredArgsConstructor
public class AppUserDetailsService implements UserDetailsService {
    
    private final UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userRepository.findByEmail(username)
            .orElseThrow(() -> new UsernameNotFoundException(
                "User not found: " + username
                // ⚠️ Never expose whether the account exists — use same generic message
            ));
    }
}
```

---

## 3. Authentication Architecture

### 📖 Definition
The pipeline through which credentials are verified: `AuthenticationManager` → `AuthenticationProvider` → `UserDetailsService` → `Authentication` object.

### 🔍 Deep explanation

```
Request
  │
  ▼
AbstractAuthenticationProcessingFilter
  │  extracts credentials from request
  ▼
AuthenticationManager (ProviderManager)
  │  delegates to list of AuthenticationProviders
  ▼
AuthenticationProvider (DaoAuthenticationProvider)
  │  calls UserDetailsService.loadUserByUsername()
  │  verifies password with PasswordEncoder
  ▼
Authentication (UsernamePasswordAuthenticationToken)
  │  stored in SecurityContextHolder
  ▼
Successful response
```

**DaoAuthenticationProvider internals:**
```java
// Spring's DaoAuthenticationProvider does roughly this:
public Authentication authenticate(Authentication authentication) {
    String username = authentication.getName();
    UserDetails user = userDetailsService.loadUserByUsername(username);
    
    // Checks account status
    if (!user.isEnabled()) throw new DisabledException("User disabled");
    if (!user.isAccountNonLocked()) throw new LockedException("Account locked");
    if (!user.isAccountNonExpired()) throw new AccountExpiredException("Account expired");
    
    // Verifies password
    if (!passwordEncoder.matches(authentication.getCredentials().toString(), user.getPassword())) {
        throw new BadCredentialsException("Bad credentials");
        // ⚠️ Always same exception — timing-safe, doesn't reveal which field was wrong
    }
    
    return new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
}
```

**Custom AuthenticationProvider (e.g., OTP-based):**
```java
@Component
@RequiredArgsConstructor
public class OtpAuthenticationProvider implements AuthenticationProvider {
    
    private final OtpService otpService;
    private final UserRepository userRepository;
    
    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        OtpAuthenticationToken token = (OtpAuthenticationToken) authentication;
        String phone = token.getPrincipal().toString();
        String otp = token.getCredentials().toString();
        
        if (!otpService.verify(phone, otp)) {
            throw new BadCredentialsException("Invalid OTP");
        }
        
        AppUser user = userRepository.findByPhone(phone)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        
        return new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return OtpAuthenticationToken.class.isAssignableFrom(authentication);
    }
}

// Custom token type
public class OtpAuthenticationToken extends AbstractAuthenticationToken {
    private final Object principal;
    private final Object credentials;
    
    public OtpAuthenticationToken(String phone, String otp) {
        super(null);
        this.principal = phone;
        this.credentials = otp;
        setAuthenticated(false);
    }
    
    @Override public Object getPrincipal() { return principal; }
    @Override public Object getCredentials() { return credentials; }
}
```

---

## 4. Authorization Architecture

### 📖 Definition
The mechanism that decides whether an authenticated principal can perform a specific action on a specific resource: role-based, permission-based, and expression-based access control.

### 🔍 Deep explanation

Spring Security supports multiple authorization models:

**1. Role-Based Access Control (RBAC):**
```java
// Coarse-grained: ROLE_ADMIN can do everything admins do
.requestMatchers("/admin/**").hasRole("ADMIN")
// Note: hasRole("ADMIN") adds "ROLE_" prefix automatically
// hasAuthority("ROLE_ADMIN") uses exact string — no prefix added
```

**2. Permission-Based (Fine-grained):**
```java
// Fine-grained: user:read, order:write, report:delete
@PreAuthorize("hasAuthority('order:write')")
public Order createOrder(CreateOrderRequest request) { ... }

// Even finer: domain object security
@PreAuthorize("hasPermission(#orderId, 'Order', 'read')")
public Order getOrder(Long orderId) { ... }
```

**3. ACL (Access Control List) for domain objects:**
Spring Security's ACL module stores per-object permissions in DB tables:
```
acl_class          — fully qualified class names
acl_object_identity — object instances
acl_entry          — permissions per principal per object
acl_sid            — security identities (principals)
```

**GrantedAuthority vs Role:**
```java
// Role: "ROLE_ADMIN" — coarse, hierarchical
// Authority: "order:delete" — fine-grained, non-prefixed

// Role hierarchy
@Bean
RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.fromHierarchy("""
        ROLE_ADMIN > ROLE_MANAGER
        ROLE_MANAGER > ROLE_USER
        """);
}
```

---

## 5. SecurityFilterChain Configuration

### 📖 Definition
The `SecurityFilterChain` bean (Spring Security 5.7+ replacement for extending `WebSecurityConfigurerAdapter`) defines which requests are secured, how authentication works, and which filters are active.

### ❌ Bad code
```java
// Old approach — deprecated in 5.7, removed in 6.0
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()  // ← deprecated API
            .antMatchers("/public/**").permitAll()
            .anyRequest().authenticated()
            .and()
            .formLogin();
    }
}
```

### ✅ Good code
```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity  // enables @PreAuthorize, @PostAuthorize, @Secured
public class SecurityConfig {
    
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable)  // stateless JWT API
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .authenticationProvider(authenticationProvider())
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(authEntryPoint())
                .accessDeniedHandler(accessDeniedHandler()))
            .build();
    }
    
    @Bean
    AuthenticationProvider authenticationProvider() {
        var provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }
    
    @Bean
    AuthenticationManager authenticationManager(AuthenticationConfiguration config)
        throws Exception {
        return config.getAuthenticationManager();
    }
    
    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);  // cost factor 12 (~300ms per hash)
    }
    
    @Bean
    AuthenticationEntryPoint authEntryPoint() {
        return (request, response, ex) -> {
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.getWriter().write("""
                {"error": "Unauthorized", "message": "%s"}
                """.formatted(ex.getMessage()));
        };
    }
    
    @Bean
    AccessDeniedHandler accessDeniedHandler() {
        return (request, response, ex) -> {
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.setStatus(HttpServletResponse.SC_FORBIDDEN);
            response.getWriter().write("""
                {"error": "Forbidden", "message": "Insufficient permissions"}
                """);
        };
    }
}
```

### 💻 Complete working code — Full SecurityConfig

```java
package com.example.security.config;

import com.example.security.filter.JwtAuthenticationFilter;
import com.example.security.service.AppUserDetailsService;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.MediaType;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

import jakarta.servlet.http.HttpServletResponse;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthFilter;
    private final AppUserDetailsService userDetailsService;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable)
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                // Public endpoints
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/api/v1/public/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                // Actuator
                .requestMatchers("/actuator/health", "/actuator/info").permitAll()
                .requestMatchers("/actuator/**").hasRole("ADMIN")
                // Role-specific
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/v1/reports/**").hasAnyRole("ADMIN", "MANAGER")
                // Catch-all
                .anyRequest().authenticated())
            .authenticationProvider(authenticationProvider())
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint((req, res, e) -> {
                    res.setContentType(MediaType.APPLICATION_JSON_VALUE);
                    res.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                    res.getWriter().write("{\"error\":\"Unauthorized\",\"message\":\"" + e.getMessage() + "\"}");
                })
                .accessDeniedHandler((req, res, e) -> {
                    res.setContentType(MediaType.APPLICATION_JSON_VALUE);
                    res.setStatus(HttpServletResponse.SC_FORBIDDEN);
                    res.getWriter().write("{\"error\":\"Forbidden\",\"message\":\"Access denied\"}");
                }))
            .build();
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://myapp.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

---

## 6. JWT Authentication

### 📖 Definition
JSON Web Token (JWT) is a compact, URL-safe means of representing claims between two parties. In Spring Security, JWT is used for stateless authentication: the server issues a signed token on login, and the client sends it with every request.

### 💡 Why it exists
Sessions require server-side state (session store), which doesn't scale horizontally. JWT encodes identity and claims into the token itself — the server just validates the signature without hitting a database on every request.

### 🌍 Real-world analogy
A JWT is like a signed concert ticket. The ticket (token) contains seat number, event date, and purchaser name. The venue (server) just checks the signature — it doesn't need to call TicketMaster (auth server) for every entry.

### 🔍 Deep explanation

**JWT structure:**
```
header.payload.signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQGV4LmNvbSIsInJvbGVzIjpbIlVTRVIiXSwiaWF0IjoxNjAwMDAwMDAwLCJleHAiOjE2MDAwMzYwMDB9.HMAC-SHA256(base64(header)+"."+base64(payload), secret)
```

**Header:** algorithm + type
**Payload:** subject, issued-at, expiry, custom claims
**Signature:** HMAC-SHA256(header+payload, secret) — prevents tampering

### ❌ Bad code
```java
// DON'T: Store secret in code, use weak algorithm, no expiry
String token = Jwts.builder()
    .setSubject(username)
    .signWith(SignatureAlgorithm.HS256, "password")  // ← weak, hardcoded!
    .compact();  // ← no expiry!

// DON'T: Put sensitive data in payload (it's Base64-encoded, not encrypted)
.claim("password", user.getPassword())  // ← NEVER!
.claim("ssn", user.getSocialSecurityNumber())  // ← NEVER!
```

### ✅ Good code

**JwtService:**
```java
@Service
@Slf4j
public class JwtService {
    
    @Value("${app.security.jwt.secret}")
    private String jwtSecret;
    
    @Value("${app.security.jwt.expiration-ms:900000}")  // 15 minutes default
    private long jwtExpirationMs;
    
    @Value("${app.security.jwt.refresh-expiration-ms:604800000}")  // 7 days
    private long refreshExpirationMs;
    
    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(jwtSecret);
        return Keys.hmacShaKeyFor(keyBytes);  // must be ≥ 256 bits for HS256
    }
    
    public String generateAccessToken(UserDetails userDetails) {
        return generateToken(userDetails, jwtExpirationMs, Map.of(
            "type", "ACCESS",
            "roles", userDetails.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.toList())
        ));
    }
    
    public String generateRefreshToken(UserDetails userDetails) {
        return generateToken(userDetails, refreshExpirationMs, Map.of("type", "REFRESH"));
    }
    
    private String generateToken(UserDetails user, long expirationMs, Map<String, Object> extraClaims) {
        Instant now = Instant.now();
        return Jwts.builder()
            .claims(extraClaims)
            .subject(user.getUsername())
            .issuedAt(Date.from(now))
            .expiration(Date.from(now.plusMillis(expirationMs)))
            .signWith(getSigningKey())
            .compact();
    }
    
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }
    
    public boolean isTokenValid(String token, UserDetails userDetails) {
        String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }
    
    private boolean isTokenExpired(String token) {
        return extractClaim(token, Claims::getExpiration).before(new Date());
    }
    
    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }
    
    private Claims extractAllClaims(String token) {
        try {
            return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload();
        } catch (ExpiredJwtException ex) {
            log.debug("JWT token expired: {}", ex.getMessage());
            throw ex;  // let filter handle it
        } catch (JwtException ex) {
            log.warn("Invalid JWT token: {}", ex.getMessage());
            throw new BadCredentialsException("Invalid token");
        }
    }
}
```

**JWT Filter:**
```java
@Component
@RequiredArgsConstructor
@Slf4j
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;
    
    @Override
    protected void doFilterInternal(
        HttpServletRequest request,
        HttpServletResponse response,
        FilterChain filterChain
    ) throws ServletException, IOException {
        
        String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }
        
        String token = authHeader.substring(7);
        
        try {
            String username = jwtService.extractUsername(token);
            
            // Only authenticate if no existing authentication
            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);
                
                if (jwtService.isTokenValid(token, userDetails)) {
                    var authToken = UsernamePasswordAuthenticationToken.authenticated(
                        userDetails,
                        null,
                        userDetails.getAuthorities()
                    );
                    authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                    SecurityContextHolder.getContext().setAuthentication(authToken);
                }
            }
        } catch (ExpiredJwtException ex) {
            log.debug("JWT token expired for request: {}", request.getRequestURI());
            // Don't set authentication — will hit security chain and return 401
        } catch (Exception ex) {
            log.warn("JWT processing failed: {}", ex.getMessage());
        }
        
        filterChain.doFilter(request, response);
    }
    
    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        // Skip filter for public endpoints
        String path = request.getServletPath();
        return path.startsWith("/api/v1/auth/") || path.startsWith("/api/v1/public/");
    }
}
```

**Auth Controller:**
```java
@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
public class AuthController {
    
    private final AuthenticationManager authManager;
    private final JwtService jwtService;
    private final UserService userService;
    private final RefreshTokenService refreshTokenService;
    
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@Valid @RequestBody LoginRequest request) {
        Authentication auth = authManager.authenticate(
            new UsernamePasswordAuthenticationToken(request.email(), request.password())
        );
        
        AppUser user = (AppUser) auth.getPrincipal();
        String accessToken = jwtService.generateAccessToken(user);
        String refreshToken = refreshTokenService.createRefreshToken(user);
        
        return ResponseEntity.ok(new AuthResponse(accessToken, refreshToken, "Bearer"));
    }
    
    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(@Valid @RequestBody RefreshRequest request) {
        return refreshTokenService.findByToken(request.refreshToken())
            .map(refreshTokenService::verifyExpiration)
            .map(RefreshToken::getUser)
            .map(user -> {
                String accessToken = jwtService.generateAccessToken(user);
                return ResponseEntity.ok(new AuthResponse(accessToken, request.refreshToken(), "Bearer"));
            })
            .orElseThrow(() -> new TokenRefreshException("Refresh token not found"));
    }
    
    @PostMapping("/logout")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<Void> logout(@Valid @RequestBody RefreshRequest request) {
        refreshTokenService.deleteByToken(request.refreshToken());
        SecurityContextHolder.clearContext();
        return ResponseEntity.noContent().build();
    }
    
    @PostMapping("/register")
    public ResponseEntity<UserResponse> register(@Valid @RequestBody RegisterRequest request) {
        AppUser user = userService.register(request);
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(UserResponse.from(user));
    }
}

record LoginRequest(@NotBlank String email, @NotBlank String password) {}
record RefreshRequest(@NotBlank String refreshToken) {}
record RegisterRequest(@NotBlank String email, @Size(min=8) String password, String fullName) {}
record AuthResponse(String accessToken, String refreshToken, String tokenType) {}
```

---

## 7. OAuth2 and OpenID Connect

### 📖 Definition
OAuth2 is an authorization framework allowing third-party services to access user resources without sharing credentials. OpenID Connect (OIDC) adds identity layer on top of OAuth2. Spring Security provides both OAuth2 client (your app uses Google/GitHub login) and OAuth2 resource server (your API validates tokens from an auth server).

### 🌍 Real-world analogy
OAuth2 = "Login with Google" button. Google acts as the bouncer (auth server). Your app never sees the password — it just gets a token proving the user logged in with Google.

### 🔍 Deep explanation

**OAuth2 flows:**
- **Authorization Code** — Web apps with a backend (most secure, uses PKCE for SPAs)
- **Client Credentials** — Service-to-service (no user involved)
- **Implicit** — Deprecated, replaced by Authorization Code + PKCE
- **Device Code** — CLI tools, smart TVs

**Spring Security OAuth2 Client (Google login):**
```yaml
# application.yml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: openid, profile, email
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
```

```java
@Bean
SecurityFilterChain oauth2FilterChain(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/login**").permitAll()
            .anyRequest().authenticated())
        .oauth2Login(oauth2 -> oauth2
            .loginPage("/login")
            .successHandler(oauth2SuccessHandler())
            .userInfoEndpoint(ui -> ui
                .userService(customOAuth2UserService())))  // custom user mapping
        .build();
}

@Service
public class CustomOAuth2UserService extends DefaultOAuth2UserService {
    @Override
    public OAuth2User loadUser(OAuth2UserRequest request) throws OAuth2AuthenticationException {
        OAuth2User oAuth2User = super.loadUser(request);
        
        String registrationId = request.getClientRegistration().getRegistrationId();
        String email = oAuth2User.getAttribute("email");
        
        // Provision user in your DB if not exists
        userService.provisionOAuthUser(email, registrationId, oAuth2User.getAttributes());
        
        return oAuth2User;
    }
}
```

**OAuth2 Resource Server (validating JWT from Keycloak/Auth0):**
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/myapp
          # Spring auto-fetches JWKS from issuer-uri/.well-known/openid-configuration
```

```java
@Bean
SecurityFilterChain resourceServerChain(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth2 -> oauth2
            .jwt(jwt -> jwt
                .jwtAuthenticationConverter(jwtAuthConverter())))
        .build();
}

@Bean
JwtAuthenticationConverter jwtAuthConverter() {
    JwtGrantedAuthoritiesConverter authoritiesConverter = new JwtGrantedAuthoritiesConverter();
    authoritiesConverter.setAuthoritiesClaimName("roles");  // Keycloak uses "roles"
    authoritiesConverter.setAuthorityPrefix("ROLE_");
    
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(authoritiesConverter);
    return converter;
}
```

---

## 8. Method-Level Security

### 📖 Definition
`@EnableMethodSecurity` unlocks annotations that enforce security at the method level: `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`, and `@Secured`.

### 🔍 Deep explanation

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    
    // SpEL expression — evaluated before method executes
    @PreAuthorize("hasRole('ADMIN') or hasAuthority('order:read')")
    public List<Order> getAllOrders() { ... }
    
    // Access method argument in expression
    @PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
    public List<Order> getOrdersByUser(UUID userId) { ... }
    
    // Evaluated AFTER method — can access return value via #returnObject
    @PostAuthorize("returnObject.ownerId == authentication.principal.id or hasRole('ADMIN')")
    public Order getOrder(Long orderId) { ... }
    
    // Filter collection argument — removes elements that don't match
    @PreFilter("filterObject.ownerId == authentication.principal.id")
    public List<Order> bulkUpdate(List<Order> orders) { ... }
    
    // Filter returned collection
    @PostFilter("filterObject.ownerId == authentication.principal.id or hasRole('ADMIN')")
    public List<Order> getVisibleOrders() { ... }
    
    // Legacy annotation — limited to role checks only
    @Secured({"ROLE_ADMIN", "ROLE_MANAGER"})
    public void deleteOrder(Long orderId) { ... }
}
```

**Custom Security Expression:**
```java
@Component("orderSecurity")  // bean name used in SpEL
public class OrderSecurityExpression {
    
    private final OrderRepository orderRepository;
    
    public boolean canAccessOrder(Authentication auth, Long orderId) {
        AppUser user = (AppUser) auth.getPrincipal();
        return orderRepository.findById(orderId)
            .map(order -> order.getOwnerId().equals(user.getId()) ||
                          user.getAuthorities().stream()
                              .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN")))
            .orElse(false);
    }
}

// Usage:
@PreAuthorize("@orderSecurity.canAccessOrder(authentication, #orderId)")
public Order getOrder(Long orderId) { ... }
```

---

## 9. CSRF, CORS, and Session Management

### 📖 Definition
- **CSRF** — Cross-Site Request Forgery: attacker tricks user's browser into making requests to your app
- **CORS** — Cross-Origin Resource Sharing: browser security preventing unauthorized cross-origin requests
- **Session Management** — Controls how Spring Security tracks authentication state

### 🔍 Deep explanation

**CSRF:**
```java
// ✅ Stateless JWT API: disable CSRF (no cookies = no CSRF attack vector)
.csrf(AbstractHttpConfigurer::disable)

// ✅ Traditional form-based: keep CSRF, use cookie-based token
.csrf(csrf -> csrf
    .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
    .csrfTokenRequestHandler(new SpaCsrfTokenRequestHandler()))

// CSRF token in forms:
// Thymeleaf adds it automatically: th:action="@{/login}"
// React must read from cookie and send as X-XSRF-TOKEN header
```

**CORS configuration:**
```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    
    // ❌ Never in production:
    // config.addAllowedOrigin("*");  — allows any origin!
    
    // ✅ Specific origins only:
    config.setAllowedOrigins(List.of(
        "https://app.example.com",
        "https://admin.example.com"
    ));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-Requested-With"));
    config.setExposedHeaders(List.of("X-Total-Count")); // headers frontend can read
    config.setAllowCredentials(true);  // ← required for cookies/Authorization header
    config.setMaxAge(3600L);  // preflight cache: 1 hour

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

**Session management:**
```java
// Stateless (JWT):
.sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

// Stateful (traditional):
.sessionManagement(s -> s
    .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
    .maximumSessions(1)  // one active session per user
    .maxSessionsPreventsLogin(false)  // new login kicks old session
    .sessionRegistry(sessionRegistry()))
    .sessionFixation().migrateSession()  // new session ID after login (prevents fixation)
```

---

## 10. Password Encoding

### 📖 Definition
Spring Security's `PasswordEncoder` interface abstracts password hashing. Never store raw passwords — always hash with a modern algorithm.

### 🔍 Deep explanation

```java
// DelegatingPasswordEncoder — handles multiple algorithms, supports migration
@Bean
PasswordEncoder passwordEncoder() {
    // Stores prefix: {bcrypt}$2a$12$..., {argon2}..., {noop}plaintext
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

// BCrypt — most common, adaptive cost factor
new BCryptPasswordEncoder(12)  // cost 10-12 for login (300-800ms), 4 for tests

// Argon2 — winner of Password Hashing Competition, memory-hard
new Argon2PasswordEncoder(
    16,    // salt length
    32,    // hash length
    1,     // parallelism
    16384, // memory (KB)
    2      // iterations
)

// SCrypt — also memory-hard
SCryptPasswordEncoder.defaultsForSpringSecurity_v5_8()

// PBKDF2 — NIST-recommended, HSM-friendly
Pbkdf2PasswordEncoder.defaultsForSpringSecurity_v5_8()
```

**Password policy:**
```java
@Component
public class PasswordValidationService {
    
    // Hibernate Validator custom constraint
    public void validatePassword(String password) {
        if (password.length() < 12) throw new InvalidPasswordException("Too short");
        if (!password.matches(".*[A-Z].*")) throw new InvalidPasswordException("Needs uppercase");
        if (!password.matches(".*[0-9].*")) throw new InvalidPasswordException("Needs digit");
        if (!password.matches(".*[!@#$%^&*].*")) throw new InvalidPasswordException("Needs special char");
    }
    
    // Check against HaveIBeenPwned (k-anonymity safe)
    public boolean isPwned(String password) {
        String sha1 = DigestUtils.sha1Hex(password).toUpperCase();
        String prefix = sha1.substring(0, 5);
        // Query https://api.pwnedpasswords.com/range/{prefix}
        // Check if suffix appears in response
        return pwnedPasswordClient.checkSuffix(prefix, sha1.substring(5));
    }
}
```

---

## 11. Testing Security

### 📖 Definition
Spring Security Test provides `@WithMockUser`, `@WithUserDetails`, and MockMvc security integration to test secured endpoints and method security.

### 💻 Complete working code

```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityIntegrationTest {

    @Autowired MockMvc mockMvc;
    @Autowired UserRepository userRepository;
    @Autowired PasswordEncoder passwordEncoder;
    @Autowired JwtService jwtService;

    @Test
    void publicEndpoint_noAuth_returns200() throws Exception {
        mockMvc.perform(get("/api/v1/public/products"))
            .andExpect(status().isOk());
    }

    @Test
    void protectedEndpoint_noAuth_returns401() throws Exception {
        mockMvc.perform(get("/api/v1/orders"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "USER")  // creates mock Authentication in SecurityContext
    void protectedEndpoint_withUser_returns200() throws Exception {
        mockMvc.perform(get("/api/v1/orders"))
            .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "USER")
    void adminEndpoint_withUser_returns403() throws Exception {
        mockMvc.perform(get("/api/v1/admin/users"))
            .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminEndpoint_withAdmin_returns200() throws Exception {
        mockMvc.perform(get("/api/v1/admin/users"))
            .andExpect(status().isOk());
    }

    @Test
    void login_validCredentials_returnsJwtTokens() throws Exception {
        // Setup test user
        AppUser user = userRepository.save(AppUser.builder()
            .email("test@example.com")
            .passwordHash(passwordEncoder.encode("Password123!"))
            .roles(Set.of(Role.USER))
            .build());

        String body = """
            {"email": "test@example.com", "password": "Password123!"}
            """;

        MvcResult result = mockMvc.perform(post("/api/v1/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content(body))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.accessToken").isNotEmpty())
            .andExpect(jsonPath("$.refreshToken").isNotEmpty())
            .andReturn();
    }

    @Test
    void protectedEndpoint_withValidJwt_returns200() throws Exception {
        AppUser user = createTestUser();
        String token = jwtService.generateAccessToken(user);

        mockMvc.perform(get("/api/v1/orders")
                .header(HttpHeaders.AUTHORIZATION, "Bearer " + token))
            .andExpect(status().isOk());
    }

    @Test
    void protectedEndpoint_withExpiredJwt_returns401() throws Exception {
        String expiredToken = generateExpiredToken();

        mockMvc.perform(get("/api/v1/orders")
                .header(HttpHeaders.AUTHORIZATION, "Bearer " + expiredToken))
            .andExpect(status().isUnauthorized());
    }
}

// Method security tests
@SpringBootTest
class OrderServiceSecurityTest {
    
    @Autowired OrderService orderService;
    
    @Test
    @WithMockUser(username = "user@example.com", roles = "USER")
    void getUserOrders_ownOrders_returnsOrders() {
        // test accessing own orders
    }
    
    @Test
    @WithMockUser(username = "other@example.com", roles = "USER")
    void getOrder_otherUsersOrder_throwsAccessDeniedException() {
        assertThrows(AccessDeniedException.class, () ->
            orderService.getOrder(SOME_ORDER_ID));
    }
    
    @Test
    @WithUserDetails("admin@example.com")  // loads from real UserDetailsService
    void getOrder_asAdmin_returnsOrder() {
        assertDoesNotThrow(() -> orderService.getOrder(SOME_ORDER_ID));
    }
}
```

---

## 12. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| `permitAll()` for all actuator endpoints | Exposes heap dump, shutdown, env | Expose only `health`, `info` publicly |
| Storing JWT secret in `application.properties` | Secret in version control | Use environment variable or Vault |
| Not invalidating tokens on logout | Revoked tokens still work | Use token blacklist or short expiry + refresh |
| `addAllowedOrigin("*")` with credentials | CORS bypass | Use explicit origins with `allowCredentials(true)` |
| `HttpMethod` not specified in matchers | GET `/admin` allowed, POST `/admin` not | Always specify methods for sensitive endpoints |
| Returning 404 for unauthorized resources | Information disclosure | Return 403 even if resource doesn't exist |
| Catching `AuthenticationException` silently | Auth failures ignored | Let Spring Security handle them |
| `BCryptPasswordEncoder(4)` in production | Too weak | Use cost 10-12 in production |
| Logging username/password in debug | Credentials in logs | Never log credentials |
| Trusting `X-Forwarded-For` without proxy validation | IP spoofing | Only trust if behind known proxy |

---

## 13. Version Evolution

| Version | Key Changes |
|---------|-------------|
| Spring Security 4.x | Default CSRF protection, Spring MVC integration |
| Spring Security 5.0 | `PasswordEncoderFactories`, OAuth2 client built-in |
| Spring Security 5.2 | `RSocket` security, Kotlin DSL |
| Spring Security 5.4 | `SecurityFilterChain` bean-based config |
| Spring Security 5.7 | `WebSecurityConfigurerAdapter` deprecated |
| Spring Security 6.0 | `WebSecurityConfigurerAdapter` removed, Java 17+ required, `requestMatchers` replaces `antMatchers`/`mvcMatchers` |
| Spring Security 6.1 | Method security `@EnableMethodSecurity` default, `AuthorizationManager` replaces `AccessDecisionManager` |
| Spring Security 6.2 | PassKeys support, improved OAuth2 token introspection |
| Spring Security 6.3 | Observability integration, improved authorization events |

---

## 14. Best Practices

1. **Principle of least privilege** — Start with `denyAll()`, explicitly allow only what's needed
2. **Stateless APIs** — Use JWT + `STATELESS` session policy for REST APIs; avoid server-side sessions
3. **Short-lived access tokens** — 15 minutes for access tokens; use refresh tokens for renewal
4. **Rotate secrets** — JWT signing keys should be rotated; use asymmetric keys (RS256) in distributed systems
5. **Store secrets externally** — AWS Secrets Manager, HashiCorp Vault — never in code or properties files
6. **Fail securely** — On authentication error, always return the same error message to prevent user enumeration
7. **Rate limiting** — Prevent brute force; use bucket4j or Resilience4j with Spring Security
8. **Audit logging** — Log all authentication events (login, logout, failed attempts) with IP and timestamp
9. **HTTPS everywhere** — Use `requiresChannel().anyRequest().requiresSecure()` to redirect HTTP to HTTPS
10. **Security headers** — Configure `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security` via `headers()` DSL

---

## 15. Interview Q&A

**Q1: What is the difference between `Authentication` and `Authorization`?**

Authentication verifies *who you are* (presenting credentials → verified identity). Authorization verifies *what you're allowed to do* (verified identity → checking permissions). In Spring Security: `AuthenticationManager` handles authentication; `AuthorizationManager` (or `AccessDecisionManager` in older versions) handles authorization. Authentication happens first — if it fails, authorization is never reached.

**Q2: How does JWT differ from session-based authentication?**

| Aspect | Session | JWT |
|--------|---------|-----|
| State | Server-side (session store) | Stateless (self-contained token) |
| Scalability | Requires sticky sessions or shared store | Horizontally scalable |
| Revocation | Instant (delete session) | Hard — need blacklist or short expiry |
| Size | Small session ID cookie | Larger token (bytes to KB) |
| Use case | Traditional web apps | REST APIs, microservices |

**Q3: How do you prevent JWT token theft?**

- Short expiry (15 min access / 7 day refresh) — minimizes theft window
- Refresh token rotation — issue new refresh token on each refresh; invalidate old one
- Refresh token families — if stolen refresh token reused, invalidate entire family
- HTTP-only cookies for refresh tokens — inaccessible to JavaScript (prevents XSS theft)
- Token binding — bind token to client certificate (mutual TLS)
- Secure + SameSite=Strict cookie flags

**Q4: What is CSRF and when should you disable it in Spring Security?**

CSRF (Cross-Site Request Forgery) exploits the browser's automatic cookie sending: a malicious site can trigger state-changing requests (POST, DELETE) to your site using the victim's active session. Spring Security's CSRF protection adds a server-generated token to every form that must be submitted back.

**Disable when:** Using stateless JWT (no cookies = no CSRF vector), since `Authorization: Bearer` header cannot be set cross-origin. **Keep enabled when:** Using session cookies (traditional form-based apps).

**Q5: Explain the Spring Security filter chain order.**

Spring Security's filters are ordered and execute in sequence:
1. `SecurityContextPersistenceFilter` — loads existing SecurityContext from store
2. `UsernamePasswordAuthenticationFilter` — handles form login
3. `BearerTokenAuthenticationFilter` — validates JWT/OAuth2 tokens  
4. `AnonymousAuthenticationFilter` — sets anonymous auth if nothing set yet
5. `SessionManagementFilter` — validates session constraints
6. `ExceptionTranslationFilter` — converts `AuthenticationException`/`AccessDeniedException` to HTTP responses
7. `AuthorizationFilter` — makes the final allow/deny decision

Custom filters are inserted relative to existing ones using `addFilterBefore()`/`addFilterAfter()`.
