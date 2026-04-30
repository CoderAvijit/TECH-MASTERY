# Low-Level Design (LLD) — Complete Guide
### Object-Oriented Design · UML · Design Patterns · Real-World Systems

> **Prerequisite:** This file assumes OOP fundamentals are covered in `javawithoops.md` (same folder). LLD.md focuses on **how to apply OOP to design real systems** — not repeat OOP theory.

---

## TABLE OF CONTENTS

- [1. What is Low-Level Design?](#1-what-is-low-level-design)
- [2. LLD vs HLD — The Full Comparison](#2-lld-vs-hld--the-full-comparison)
- [3. The LLD Problem-Solving Framework](#3-the-lld-problem-solving-framework)
- [4. UML for LLD — All Diagram Types](#4-uml-for-lld--all-diagram-types)
- [5. Identifying Classes, Relationships & Responsibilities](#5-identifying-classes-relationships--responsibilities)
- [6. Design Patterns in LLD Context](#6-design-patterns-in-lld-context)
- [7. LLD Problem: Parking Lot System](#7-lld-problem-parking-lot-system)
- [8. LLD Problem: Chess Game](#8-lld-problem-chess-game)
- [9. LLD Problem: ATM Machine](#9-lld-problem-atm-machine)
- [10. LLD Problem: Elevator System](#10-lld-problem-elevator-system)
- [11. LLD Problem: Hotel Booking System](#11-lld-problem-hotel-booking-system)
- [12. LLD Problem: Movie Ticket Booking (BookMyShow)](#12-lld-problem-movie-ticket-booking-bookmyshow)
- [13. LLD Problem: Ride Sharing (Uber/Lyft)](#13-lld-problem-ride-sharing-uberlyt)
- [14. LLD Problem: LRU Cache](#14-lld-problem-lru-cache)
- [15. LLD Problem: Snake and Ladder](#15-lld-problem-snake-and-ladder)
- [16. Common LLD Mistakes](#16-common-lld-mistakes)
- [17. Best Practices](#17-best-practices)
- [18. Interview Q&A — LLD](#18-interview-qa--lld)

---

## 1. What is Low-Level Design?

### 📖 Definition

Low-Level Design (LLD) is the process of translating a system's requirements into a detailed class-level design — defining **classes, their attributes, methods, relationships, design patterns, and interactions** that will be directly implemented in code.

LLD answers: *"How exactly will this system be built?"*

```
Requirements → LLD → Code

LLD deliverables:
  ├── Class diagrams (entities, relationships)
  ├── Sequence diagrams (interaction flows)
  ├── Design pattern choices (Singleton, Factory, Observer...)
  ├── Interface contracts (APIs between components)
  └── Data flow and state machines
```

### 💡 Why It Exists

Without LLD:
- Developers make inconsistent micro-decisions → spaghetti code
- Missing edge cases discovered late in development (expensive)
- No shared understanding of system structure across the team
- No guide for code review — "good" is undefined

With LLD:
- Blueprint before coding — catch design flaws on paper
- Consistent, maintainable, extensible codebase
- Faster onboarding — new developers read the design, not the code
- Interview signal: shows you can think before you type

### 🌍 Real-World Analogy

LLD is the **architectural blueprint** of a building. HLD is the city plan (which areas have offices, residential, parks). LLD is the floor plan of a single building — room layout, door positions, plumbing routes, electrical wiring. A builder cannot construct a building from a city map alone; they need the floor plan.

### 🔍 Deep Explanation

**LLD scope:**
- Class granularity: each class has one clear responsibility
- Method signatures: parameters, return types, exceptions
- Relationship types: HAS-A vs IS-A, cardinalities
- State management: what state does each class own?
- Design patterns: which patterns solve which problems here?
- Threading considerations: which classes need to be thread-safe?

**What LLD is NOT:**
- Implementation details (which framework, which library)
- Infrastructure decisions (which database, which cloud)
- Algorithm internals (those are algorithmic design, not LLD)

---

## 2. LLD vs HLD — The Full Comparison

### 📖 Definition

| Dimension | HLD (High-Level Design) | LLD (Low-Level Design) |
|-----------|------------------------|----------------------|
| **Scope** | Entire system | Individual component/module |
| **Audience** | Architects, tech leads, stakeholders | Developers, tech leads |
| **Abstraction** | Systems and services | Classes and methods |
| **Decisions** | Technology stack, DB choice, deployment | Class structure, design patterns, APIs |
| **Output** | Architecture diagram, data flow, API contracts | Class diagram, sequence diagram, code skeleton |
| **Time** | Hours to days | Days to weeks |
| **Changes cost** | Very high (architectural debt) | Moderate (refactoring) |

### 🔍 Deep Explanation

```
System: Online Food Delivery Platform

HLD decisions:
  ├── Microservices: OrderService, UserService, RestaurantService, DeliveryService
  ├── Message broker: Kafka for order events
  ├── Database: PostgreSQL for orders, Redis for sessions, Elasticsearch for restaurant search
  ├── CDN: CloudFront for static assets
  └── Load balancer: AWS ALB

LLD decisions (for OrderService only):
  ├── Class: Order, OrderItem, OrderStatus (enum), OrderRepository
  ├── Pattern: State Machine for order lifecycle
  ├── Pattern: Observer for order status notifications
  ├── Pattern: Strategy for discount calculation
  └── Interface: OrderRepository (swappable between DB implementations)
```

---

## 3. The LLD Problem-Solving Framework

### 📖 Definition

A repeatable 6-step process to solve any LLD problem in interviews or real projects.

### 🔍 Deep Explanation — The 6 Steps

```
Step 1: CLARIFY REQUIREMENTS (5 minutes)
  Ask functional questions:
    - Who are the actors/users?
    - What are the core use cases? (Top 5)
    - What are the constraints? (single server? distributed?)
  Ask non-functional:
    - Scale: 100 users or 100M users?
    - Consistency: eventual or strong?
    - Availability: 99.9% or 99.999%?
  Output: Confirmed use case list

Step 2: IDENTIFY ENTITIES (5 minutes)
  Noun extraction from requirements:
    "A customer books a hotel room for a date range"
    → Customer, Hotel, Room, Booking, DateRange
  Filter: which nouns deserve their own class?
    - Has its own data? → class
    - Has its own behavior? → class
    - Is it just a value? → field or Value Object (record)

Step 3: DEFINE RELATIONSHIPS (5 minutes)
  For each pair of classes, determine:
    IS-A  (inheritance)   → Animal → Dog
    HAS-A (composition)   → Order HAS-A List<OrderItem>
    USES  (association)   → OrderService USES OrderRepository
    Creates (dependency)  → Factory creates Product

Step 4: ASSIGN RESPONSIBILITIES (5 minutes)
  Each class: what does it know? what can it do?
  Apply SRP: one reason to change per class
  Apply tell-don't-ask: tell objects what to do, don't query their state and decide

Step 5: CHOOSE DESIGN PATTERNS (5 minutes)
  Map problems to patterns:
    "need one instance"          → Singleton
    "creating family of objects" → Factory / Abstract Factory
    "add behavior dynamically"   → Decorator
    "notify on state change"     → Observer
    "pluggable algorithm"        → Strategy
    "sequence of states"         → State Machine
    "undo/redo"                  → Command

Step 6: CODE THE SKELETON (remaining time)
  - Interfaces first, then implementations
  - Happy path first, then edge cases
  - Always compile-check mentally: every reference must resolve
```

### ✅ Applying the Framework — Example: "Design a Parking Lot"

```
Step 1 – Clarify:
  Actors: Driver, Parking Attendant, Admin
  Use cases: Park vehicle, Retrieve vehicle, Calculate fee, Track availability
  Constraints: Single building, multiple floors, multiple spot sizes
  Non-functional: Single server, not distributed

Step 2 – Entities:
  ParkingLot, Floor, ParkingSpot, Vehicle, Ticket, Payment, ParkingFee

Step 3 – Relationships:
  ParkingLot HAS-A List<Floor>
  Floor HAS-A List<ParkingSpot>
  ParkingSpot HAS-A Vehicle (when occupied)
  Ticket HAS-A Vehicle, ParkingSpot, entryTime

Step 4 – Responsibilities:
  ParkingLot: find available spot, assign spot, release spot
  ParkingSpot: knows its type (SMALL/MEDIUM/LARGE), knows if occupied
  FeeCalculator: compute fee (Strategy — different fee schedules)
  Ticket: holds entry info, computes duration

Step 5 – Patterns:
  Singleton: ParkingLot (one lot)
  Strategy: FeeCalculator (hourly, flat, premium)
  Observer: availability updates to display boards
  Factory: SpotFactory for creating appropriate spot types

Step 6 – Code: (see Section 7)
```

---

## 4. UML for LLD — All Diagram Types

### 📖 Definition

UML (Unified Modeling Language) is a standardized visual notation for software design. In LLD, the three most useful diagram types are:
1. **Class Diagram** — static structure (classes, relationships)
2. **Sequence Diagram** — dynamic behavior (message flow over time)
3. **State Diagram** — lifecycle of a single entity

### 🔍 Class Diagram Notation

```
┌─────────────────────────────────┐
│         <<interface>>           │
│           Vehicle               │
├─────────────────────────────────┤
│ + getType(): VehicleType        │
│ + getLicensePlate(): String     │
└─────────────────────────────────┘
                ▲
                │ implements
    ┌───────────┴───────────┐
    │                       │
┌───┴──────────┐   ┌────────┴─────┐
│     Car      │   │    Truck     │
├──────────────┤   ├──────────────┤
│ - make: Str  │   │ - payload: D │
│ - model: Str │   │              │
├──────────────┤   ├──────────────┤
│ + getType()  │   │ + getType()  │
└──────────────┘   └──────────────┘

Relationships:
  ──────────→   Association (A uses B)
  ◇──────────→  Aggregation (A has B, B survives without A)
  ◆──────────→  Composition (A owns B, B dies with A)
  ────────────▷ Inheritance (A extends B)
  - - - - - -▷ Realization (A implements B)
  - - - - - →  Dependency (A depends on B)

Multiplicity:
  1           exactly one
  0..1        optional
  *           zero or many
  1..*        one or many

Access modifiers:
  +  public
  -  private
  #  protected
  ~  package-private
```

### 🔍 Sequence Diagram — Parking Lot Park Flow

```
Driver    ParkingLot    Floor     ParkingSpot    Ticket
  │            │           │           │            │
  │─park(v)──→│           │           │            │
  │            │─findSpot()→           │            │
  │            │           │─available?→           │
  │            │           │←──────────│            │
  │            │←──────────│           │            │
  │            │─────────────────assign(v)─→        │
  │            │─createTicket()────────────────────→│
  │            │←──────────────────────────────────│
  │←──ticket──│           │           │            │
```

### 🔍 State Diagram — Order Lifecycle

```
                  ┌──────────┐
              ──→ │ PENDING  │
                  └────┬─────┘
                       │ payment confirmed
                  ┌────▼─────┐
                  │CONFIRMED │
                  └────┬─────┘
                       │ restaurant accepts
                  ┌────▼──────┐
                  │PREPARING  │
                  └────┬──────┘
                       │ ready for pickup
                  ┌────▼──────┐
                  │ OUT FOR   │
                  │ DELIVERY  │
                  └────┬──────┘
                       │ delivered
                  ┌────▼──────┐
                  │DELIVERED  │
                  └───────────┘

Every state also has edge: ──CANCELLED──→ [CANCELLED]
```

### 🎯 Best Practices — UML

1. Draw class diagram BEFORE writing a single line of code
2. Keep diagrams at the right level — don't show every getter/setter
3. Use sequence diagrams for non-obvious flows (async, error paths)
4. Use state diagrams for any entity with a lifecycle (Order, Booking, Ticket)
5. Review: can a new developer understand the system from diagrams alone?

---

## 5. Identifying Classes, Relationships & Responsibilities

### 📖 Definition

The discipline of **class identification** is extracting the right set of collaborating classes from requirements — not too many (over-engineering), not too few (under-modeling).

### 🔍 Noun/Verb Analysis Technique

```
Requirement: "A customer can search for available hotel rooms,
              book a room for a date range, make payment,
              and cancel their reservation up to 24 hours before check-in."

NOUNS (candidate classes):
  Customer, Hotel, Room, Booking/Reservation, DateRange, Payment

VERBS (candidate methods):
  search → HotelSearchService.search(criteria)
  book   → BookingService.createBooking(customer, room, dates)
  pay    → PaymentService.processPayment(booking, paymentInfo)
  cancel → BookingService.cancel(bookingId)

ADJECTIVES (candidate enums/states):
  available → RoomStatus.AVAILABLE
  cancelled → BookingStatus.CANCELLED
```

### 🔍 Responsibility Assignment — CRC Cards

CRC = **C**lass, **R**esponsibilities, **C**ollaborators

```
┌──────────────────────────────────────────────────┐
│ Class: BookingService                            │
├────────────────────────┬─────────────────────────┤
│ Responsibilities        │ Collaborators            │
├────────────────────────┼─────────────────────────┤
│ Create booking          │ RoomRepository           │
│ Cancel booking          │ CustomerRepository       │
│ Check availability      │ PaymentService           │
│ Apply cancellation rule │ NotificationService      │
└────────────────────────┴─────────────────────────┘

┌──────────────────────────────────────────────────┐
│ Class: Room                                      │
├────────────────────────┬─────────────────────────┤
│ Responsibilities        │ Collaborators            │
├────────────────────────┼─────────────────────────┤
│ Know its own type       │ RoomType (enum)          │
│ Know its price          │ PricingPolicy            │
│ Know its availability   │ BookingRepository        │
│ Track its amenities     │ —                        │
└────────────────────────┴─────────────────────────┘
```

### 🔍 Value Objects vs Entities

```
Entity: has identity, mutable state, tracked over time
  → Customer (has an ID, state changes: name, address update)
  → Order    (has an ID, state: PENDING → CONFIRMED → DELIVERED)

Value Object: defined by its values, immutable, no identity
  → Money(100, "USD")   — two Money(100, "USD") are identical
  → Address(street, city, zip) — no individual identity
  → DateRange(from, to)
  → EmailAddress("alice@example.com")

In Java: use record for Value Objects
  record Money(BigDecimal amount, String currency) {}
  record DateRange(LocalDate from, LocalDate to) {
      public boolean overlaps(DateRange other) { ... }
  }
```

---

## 6. Design Patterns in LLD Context

### 📖 Definition

Design patterns in LLD are not theoretical — each one solves a specific class of recurring design problem. Knowing which pattern to reach for is the mark of an experienced designer.

### 🔍 Pattern → Problem Mapping

```
CREATIONAL — how objects are created
─────────────────────────────────────────────────────────
Singleton     "I need exactly ONE instance of this class"
              → ParkingLot, DatabaseConnection, Config, Logger

Factory       "I need to create objects without specifying exact type"
              → VehicleFactory.create("CAR"), NotificationFactory

Builder       "I need to build a complex object step by step"
              → HttpRequest, Query, ReportConfig

Prototype     "I need to clone existing objects cheaply"
              → Template cloning, Object pools

Abstract Fac  "I need families of related objects"
              → UIFactory (Light/Dark), CloudFactory (AWS/GCP)

STRUCTURAL — how objects are composed
─────────────────────────────────────────────────────────
Decorator     "I need to add behavior without subclassing"
              → Logging, Caching, Encryption wrappers

Adapter       "Two incompatible interfaces need to work together"
              → Legacy payment gateway → modern interface

Facade        "Simplify a complex subsystem"
              → OrderFacade.placeOrder() hiding 5 services

Proxy         "Control access to an object"
              → Caching proxy, Security proxy, Lazy-load proxy

Composite     "Tree structures: leaf and branch treated uniformly"
              → File system, UI components, Organization hierarchy

Bridge        "Separate abstraction from implementation"
              → Shape + Color, Device + Remote

Flyweight     "Share common state to reduce memory"
              → Chess pieces, Parking spots of same type

BEHAVIORAL — how objects communicate
─────────────────────────────────────────────────────────
Observer      "When A changes, B and C should know"
              → Order status → email + SMS + push

Strategy      "Pluggable algorithm"
              → SortStrategy, FeeCalculator, DiscountPolicy

Command       "Encapsulate a request as an object (undo/redo/queue)"
              → TextEditor undo, Job queue, Macro commands

State         "Object behavior depends on current state"
              → Order lifecycle, ATM states, TrafficLight

Chain of Resp "Pass request along a handler chain"
              → Middleware pipeline, Approval workflow, Event filters

Template Meth "Algorithm skeleton, variable steps in subclasses"
              → DataExporter.export(), Report generation

Iterator      "Traverse a collection without exposing internals"
              → Custom collections, lazy sequences

Mediator      "Objects communicate through a central hub"
              → Air traffic control, Chat room, EventBus

Memento       "Capture and restore object state"
              → Undo history, Game save, Draft autosave

Visitor       "Add operations to a class hierarchy without modifying"
              → AST traversal, Document export, Tax calculation
```

### 🔍 Pattern Combinations in Real Systems

```
Online Shopping Cart:
  Cart          → Singleton (session-scoped)
  CartItem      → Composite (single item or bundle)
  PriceCalc     → Strategy (regular, member, flash-sale)
  CartObserver  → Observer (update header badge, recalculate shipping)
  CheckoutFacade→ Facade (payment + inventory + shipping + notification)
  OrderCommand  → Command (undo add-to-cart, repeat last order)

ATM Machine:
  ATM           → Singleton
  ATMState      → State (Idle, CardInserted, PINVerified, Dispensing)
  CashDispenser → Chain of Responsibility (₹500 → ₹200 → ₹100 → ₹50)
  Transaction   → Command (with rollback)
  BankFacade    → Facade (wraps core banking API)
```


---

## 7. LLD Problem: Parking Lot System

### 📖 Requirements (Clarified)

- Multiple floors, each with spots of 3 sizes: SMALL, MEDIUM, LARGE
- Vehicles: Motorcycle (SMALL), Car (MEDIUM), Truck (LARGE)
- Ticket issued on entry, fee calculated on exit
- Fee: $2/hr SMALL, $4/hr MEDIUM, $6/hr LARGE
- Display: available count per floor per type
- Single parking lot (one building)

### 🔍 Class Identification

```
Entities:     ParkingLot, Floor, ParkingSpot, Vehicle, Ticket, Payment
Enums:        SpotType, VehicleType, TicketStatus
Services:     FeeCalculator (Strategy)
Patterns:     Singleton(ParkingLot), Strategy(FeeCalculator),
              Factory(VehicleFactory), Observer(DisplayBoard)
```

### ❌ Bad Design

```java
// God class — does everything, not extensible
class ParkingLot {
    int[][] spots = new int[10][50]; // floor × spot index, 0=free 1=occupied
    Map<String, long[]> tickets = new HashMap<>(); // plateNumber → [spotIdx, floorIdx, entryTime]

    public int[] park(String plate, String type) {
        // Hardcoded spot search — no type-matching logic
        for (int f = 0; f < spots.length; f++)
            for (int s = 0; s < spots[f].length; s++)
                if (spots[f][s] == 0) {
                    spots[f][s] = 1;
                    tickets.put(plate, new long[]{f, s, System.currentTimeMillis()});
                    return new int[]{f, s};
                }
        return null;
    }

    public double exit(String plate) {
        long[] info = tickets.remove(plate);
        spots[(int)info[0]][(int)info[1]] = 0;
        long hours = (System.currentTimeMillis() - info[2]) / 3_600_000 + 1;
        return hours * 2.0; // HARDCODED — always $2, ignores vehicle type
    }
}
```

### ✅ Good Design

```
ParkingLot (Singleton)
  └── floors: List<Floor>
      └── spots: List<ParkingSpot>
            ├── type: SpotType (SMALL/MEDIUM/LARGE)
            ├── occupied: boolean
            └── currentVehicle: Vehicle

Vehicle (interface)
  ├── Motorcycle implements Vehicle  → needs SMALL
  ├── Car        implements Vehicle  → needs MEDIUM
  └── Truck      implements Vehicle  → needs LARGE

Ticket (Value Object — immutable)
  ├── ticketId, vehicle, spot, entryTime

FeeCalculator (Strategy interface)
  └── HourlyFeeCalculator implements FeeCalculator

DisplayBoard (Observer)
  └── updated whenever spot availability changes
```

### 💻 Complete Working Code

```java
import java.time.*;
import java.util.*;
import java.util.concurrent.atomic.*;

public class ParkingLotSystem {

    // ── Enums ─────────────────────────────────────────────────────────────────

    enum SpotType   { SMALL, MEDIUM, LARGE }
    enum VehicleType { MOTORCYCLE, CAR, TRUCK }

    // ── Vehicle ───────────────────────────────────────────────────────────────

    interface Vehicle {
        String      licensePlate();
        VehicleType vehicleType();
        SpotType    requiredSpotType();
    }

    record Motorcycle(String licensePlate) implements Vehicle {
        public VehicleType vehicleType()    { return VehicleType.MOTORCYCLE; }
        public SpotType    requiredSpotType(){ return SpotType.SMALL; }
    }

    record Car(String licensePlate) implements Vehicle {
        public VehicleType vehicleType()    { return VehicleType.CAR; }
        public SpotType    requiredSpotType(){ return SpotType.MEDIUM; }
    }

    record Truck(String licensePlate) implements Vehicle {
        public VehicleType vehicleType()    { return VehicleType.TRUCK; }
        public SpotType    requiredSpotType(){ return SpotType.LARGE; }
    }

    // ── Parking Spot ──────────────────────────────────────────────────────────

    static class ParkingSpot {
        private final String   spotId;
        private final SpotType type;
        private Vehicle        currentVehicle;

        ParkingSpot(String spotId, SpotType type) {
            this.spotId = spotId;
            this.type   = type;
        }

        boolean isAvailable()          { return currentVehicle == null; }
        boolean canFit(Vehicle v)      { return isAvailable() && type == v.requiredSpotType(); }
        SpotType type()                { return type; }
        String   spotId()              { return spotId; }
        Vehicle  currentVehicle()      { return currentVehicle; }

        void park(Vehicle v) {
            if (!canFit(v)) throw new IllegalStateException("Spot " + spotId + " cannot fit " + v.vehicleType());
            currentVehicle = v;
        }

        Vehicle release() {
            Vehicle v = currentVehicle;
            currentVehicle = null;
            return v;
        }
    }

    // ── Floor ─────────────────────────────────────────────────────────────────

    static class Floor {
        private final int              floorNumber;
        private final List<ParkingSpot> spots;

        Floor(int floorNumber, int small, int medium, int large) {
            this.floorNumber = floorNumber;
            this.spots = new ArrayList<>();
            for (int i = 0; i < small;  i++) spots.add(new ParkingSpot("F" + floorNumber + "-S" + i, SpotType.SMALL));
            for (int i = 0; i < medium; i++) spots.add(new ParkingSpot("F" + floorNumber + "-M" + i, SpotType.MEDIUM));
            for (int i = 0; i < large;  i++) spots.add(new ParkingSpot("F" + floorNumber + "-L" + i, SpotType.LARGE));
        }

        Optional<ParkingSpot> findAvailableSpot(Vehicle v) {
            return spots.stream().filter(s -> s.canFit(v)).findFirst();
        }

        long availableCount(SpotType type) {
            return spots.stream().filter(s -> s.type() == type && s.isAvailable()).count();
        }

        int floorNumber() { return floorNumber; }
    }

    // ── Ticket ────────────────────────────────────────────────────────────────

    record Ticket(String ticketId, Vehicle vehicle, ParkingSpot spot,
                  int floorNumber, Instant entryTime) {}

    // ── Fee Calculator (Strategy) ─────────────────────────────────────────────

    interface FeeCalculator {
        double calculate(Ticket ticket, Instant exitTime);
    }

    static class HourlyFeeCalculator implements FeeCalculator {
        private static final Map<SpotType, Double> RATES = Map.of(
            SpotType.SMALL,  2.0,
            SpotType.MEDIUM, 4.0,
            SpotType.LARGE,  6.0
        );

        @Override
        public double calculate(Ticket ticket, Instant exitTime) {
            long seconds = Duration.between(ticket.entryTime(), exitTime).getSeconds();
            long hours   = Math.max(1, (long) Math.ceil(seconds / 3600.0)); // minimum 1 hour
            return hours * RATES.get(ticket.spot().type());
        }
    }

    // ── Display Board (Observer) ──────────────────────────────────────────────

    interface ParkingObserver {
        void onAvailabilityChanged(int floor, SpotType type, long available);
    }

    static class DisplayBoard implements ParkingObserver {
        @Override
        public void onAvailabilityChanged(int floor, SpotType type, long available) {
            System.out.printf("[DISPLAY] Floor %d | %-6s | Available: %d%n", floor, type, available);
        }
    }

    // ── Parking Lot (Singleton) ────────────────────────────────────────────────

    static final class ParkingLot {
        private static ParkingLot INSTANCE;

        private final String          name;
        private final List<Floor>     floors;
        private final FeeCalculator   feeCalculator;
        private final List<ParkingObserver> observers = new ArrayList<>();
        private final Map<String, Ticket>   activeTickets = new HashMap<>();
        private final AtomicInteger   ticketCounter = new AtomicInteger(0);

        private ParkingLot(String name, List<Floor> floors, FeeCalculator feeCalculator) {
            this.name          = name;
            this.floors        = floors;
            this.feeCalculator = feeCalculator;
        }

        static synchronized ParkingLot getInstance(String name, List<Floor> floors, FeeCalculator fc) {
            if (INSTANCE == null) INSTANCE = new ParkingLot(name, floors, fc);
            return INSTANCE;
        }

        static ParkingLot getInstance() {
            if (INSTANCE == null) throw new IllegalStateException("ParkingLot not initialized");
            return INSTANCE;
        }

        void addObserver(ParkingObserver observer) { observers.add(observer); }

        public Ticket parkVehicle(Vehicle vehicle) {
            for (Floor floor : floors) {
                Optional<ParkingSpot> spot = floor.findAvailableSpot(vehicle);
                if (spot.isPresent()) {
                    ParkingSpot s = spot.get();
                    s.park(vehicle);
                    Ticket ticket = new Ticket(
                        "TKT-" + ticketCounter.incrementAndGet(),
                        vehicle, s, floor.floorNumber(), Instant.now()
                    );
                    activeTickets.put(ticket.ticketId(), ticket);
                    notifyObservers(floor, s.type());
                    System.out.printf("[PARKED] %s → Spot %s (Floor %d) | Ticket: %s%n",
                        vehicle.licensePlate(), s.spotId(), floor.floorNumber(), ticket.ticketId());
                    return ticket;
                }
            }
            throw new RuntimeException("No available spot for " + vehicle.vehicleType());
        }

        public double exitVehicle(String ticketId) {
            Ticket ticket = activeTickets.remove(ticketId);
            if (ticket == null) throw new IllegalArgumentException("Invalid ticket: " + ticketId);

            ticket.spot().release();
            Instant exitTime = Instant.now();
            double fee = feeCalculator.calculate(ticket, exitTime);

            // Find floor for observer notification
            floors.stream()
                  .filter(f -> f.floorNumber() == ticket.floorNumber())
                  .findFirst()
                  .ifPresent(f -> notifyObservers(f, ticket.spot().type()));

            System.out.printf("[EXITED] %s | Ticket: %s | Duration: %s | Fee: $%.2f%n",
                ticket.vehicle().licensePlate(), ticketId,
                Duration.between(ticket.entryTime(), exitTime).toSeconds() + "s", fee);
            return fee;
        }

        public void printAvailability() {
            System.out.println("\n=== " + name + " Availability ===");
            for (Floor f : floors) {
                for (SpotType type : SpotType.values()) {
                    System.out.printf("  Floor %d | %-6s | %d available%n",
                        f.floorNumber(), type, f.availableCount(type));
                }
            }
            System.out.println();
        }

        private void notifyObservers(Floor floor, SpotType type) {
            long available = floor.availableCount(type);
            observers.forEach(o -> o.onAvailabilityChanged(floor.floorNumber(), type, available));
        }
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) throws InterruptedException {
        List<Floor> floors = List.of(
            new Floor(1, 5, 3, 2),
            new Floor(2, 4, 4, 1)
        );

        ParkingLot lot = ParkingLot.getInstance("City Center Parking", floors, new HourlyFeeCalculator());
        lot.addObserver(new DisplayBoard());

        lot.printAvailability();

        Ticket t1 = lot.parkVehicle(new Car("KA-01-AB-1234"));
        Ticket t2 = lot.parkVehicle(new Motorcycle("KA-02-CD-5678"));
        Ticket t3 = lot.parkVehicle(new Truck("KA-03-EF-9012"));
        Ticket t4 = lot.parkVehicle(new Car("KA-04-GH-3456"));

        lot.printAvailability();

        Thread.sleep(100); // simulate time passing
        lot.exitVehicle(t1.ticketId());
        lot.exitVehicle(t2.ticketId());

        lot.printAvailability();

        // Test full floor
        try {
            // Park many cars to fill the lot
            for (int i = 0; i < 10; i++) lot.parkVehicle(new Car("TEST-" + i));
        } catch (RuntimeException e) {
            System.out.println("[FULL] " + e.getMessage());
        }
    }
}
```

### ⚠️ Common Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Using `int[][]` for spots | No type safety, no encapsulation | Use `ParkingSpot` class |
| Hardcoding fee in exit method | Cannot change fee structure | Strategy pattern: `FeeCalculator` |
| ParkingLot not Singleton | Multiple lot instances inconsistent state | Singleton with thread-safe init |
| Minimum 0 hours (free first minute) | Revenue loss | `Math.max(1, ceil(hours))` |
| No observer for display board | Display out of sync | Observer pattern on spot state change |

---

## 8. LLD Problem: Chess Game

### 📖 Requirements

- 8×8 board, 2 players (White, Black)
- All standard pieces: King, Queen, Rook, Bishop, Knight, Pawn
- Move validation per piece type
- Check and checkmate detection
- Turn management

### 🔍 Class Design

```
Board           — 8×8 grid of Cell
Cell            — knows its position (row, col), holds a Piece (nullable)
Piece (abstract)— knows Color, Position; abstract isValidMove(from, to, Board)
  ├── King, Queen, Rook, Bishop, Knight, Pawn
Player          — has Color, has Set<Piece>
Game            — manages turns, detects check/checkmate
Move            — from Cell, to Cell, captured piece (for undo)

Patterns:
  Command  → Move (undo/redo history)
  Template → Piece.move() validates then executes
  State    → Game states: WHITE_TURN, BLACK_TURN, CHECK, CHECKMATE, DRAW
  Memento  → Board snapshot for undo
```

### 💻 Complete Working Code

```java
import java.util.*;

public class ChessGame {

    // ── Enums ─────────────────────────────────────────────────────────────────

    enum Color { WHITE, BLACK }

    enum PieceType { KING, QUEEN, ROOK, BISHOP, KNIGHT, PAWN }

    enum GameState { WHITE_TURN, BLACK_TURN, CHECK, CHECKMATE, DRAW, STALEMATE }

    // ── Position (Value Object) ───────────────────────────────────────────────

    record Position(int row, int col) {
        public Position {
            if (row < 0 || row > 7 || col < 0 || col > 7)
                throw new IllegalArgumentException("Invalid position: " + row + "," + col);
        }

        boolean isValid() { return row >= 0 && row <= 7 && col >= 0 && col <= 7; }

        static boolean inBounds(int row, int col) {
            return row >= 0 && row <= 7 && col >= 0 && col <= 7;
        }

        @Override public String toString() {
            return (char)('a' + col) + String.valueOf(row + 1);
        }
    }

    // ── Piece ─────────────────────────────────────────────────────────────────

    static abstract class Piece {
        protected final Color     color;
        protected final PieceType type;
        protected       boolean   hasMoved = false;

        Piece(Color color, PieceType type) { this.color = color; this.type = type; }

        Color     color()    { return color; }
        PieceType type()     { return type;  }
        boolean   hasMoved() { return hasMoved; }
        void      markMoved(){ hasMoved = true; }

        // Each subclass validates its movement rules
        abstract List<Position> validMoves(Position from, Board board);

        boolean isEnemy(Piece other) { return other != null && other.color != this.color; }

        @Override public String toString() {
            return (color == Color.WHITE ? "W" : "B") + type.name().charAt(0);
        }
    }

    static class Rook extends Piece {
        Rook(Color c) { super(c, PieceType.ROOK); }

        @Override
        public List<Position> validMoves(Position from, Board board) {
            List<Position> moves = new ArrayList<>();
            int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
            for (int[] d : dirs) {
                for (int i = 1; i <= 7; i++) {
                    int r = from.row() + d[0]*i, c = from.col() + d[1]*i;
                    if (!Position.inBounds(r,c)) break;
                    Piece target = board.pieceAt(r, c);
                    if (target == null) { moves.add(new Position(r,c)); }
                    else { if (isEnemy(target)) moves.add(new Position(r,c)); break; }
                }
            }
            return moves;
        }
    }

    static class Bishop extends Piece {
        Bishop(Color c) { super(c, PieceType.BISHOP); }

        @Override
        public List<Position> validMoves(Position from, Board board) {
            List<Position> moves = new ArrayList<>();
            int[][] dirs = {{1,1},{1,-1},{-1,1},{-1,-1}};
            for (int[] d : dirs) {
                for (int i = 1; i <= 7; i++) {
                    int r = from.row() + d[0]*i, c = from.col() + d[1]*i;
                    if (!Position.inBounds(r,c)) break;
                    Piece target = board.pieceAt(r, c);
                    if (target == null) { moves.add(new Position(r,c)); }
                    else { if (isEnemy(target)) moves.add(new Position(r,c)); break; }
                }
            }
            return moves;
        }
    }

    static class Queen extends Piece {
        private final Rook   rookBehavior;
        private final Bishop bishopBehavior;

        Queen(Color c) {
            super(c, PieceType.QUEEN);
            rookBehavior   = new Rook(c);
            bishopBehavior = new Bishop(c);
        }

        @Override
        public List<Position> validMoves(Position from, Board board) {
            List<Position> moves = new ArrayList<>();
            moves.addAll(rookBehavior.validMoves(from, board));
            moves.addAll(bishopBehavior.validMoves(from, board));
            return moves;
        }
    }

    static class Knight extends Piece {
        Knight(Color c) { super(c, PieceType.KNIGHT); }

        @Override
        public List<Position> validMoves(Position from, Board board) {
            List<Position> moves = new ArrayList<>();
            int[][] jumps = {{2,1},{2,-1},{-2,1},{-2,-1},{1,2},{1,-2},{-1,2},{-1,-2}};
            for (int[] j : jumps) {
                int r = from.row() + j[0], c = from.col() + j[1];
                if (Position.inBounds(r,c)) {
                    Piece target = board.pieceAt(r, c);
                    if (target == null || isEnemy(target)) moves.add(new Position(r,c));
                }
            }
            return moves;
        }
    }

    static class King extends Piece {
        King(Color c) { super(c, PieceType.KING); }

        @Override
        public List<Position> validMoves(Position from, Board board) {
            List<Position> moves = new ArrayList<>();
            for (int dr = -1; dr <= 1; dr++) {
                for (int dc = -1; dc <= 1; dc++) {
                    if (dr == 0 && dc == 0) continue;
                    int r = from.row() + dr, c = from.col() + dc;
                    if (Position.inBounds(r,c)) {
                        Piece target = board.pieceAt(r, c);
                        if (target == null || isEnemy(target)) moves.add(new Position(r,c));
                    }
                }
            }
            return moves;
        }
    }

    static class Pawn extends Piece {
        Pawn(Color c) { super(c, PieceType.PAWN); }

        @Override
        public List<Position> validMoves(Position from, Board board) {
            List<Position> moves = new ArrayList<>();
            int dir = (color == Color.WHITE) ? 1 : -1;

            // Forward one
            int r1 = from.row() + dir;
            if (Position.inBounds(r1, from.col()) && board.pieceAt(r1, from.col()) == null) {
                moves.add(new Position(r1, from.col()));
                // Forward two (first move)
                if (!hasMoved) {
                    int r2 = from.row() + 2 * dir;
                    if (Position.inBounds(r2, from.col()) && board.pieceAt(r2, from.col()) == null)
                        moves.add(new Position(r2, from.col()));
                }
            }
            // Diagonal capture
            for (int dc : new int[]{-1, 1}) {
                int c = from.col() + dc;
                if (Position.inBounds(r1, c)) {
                    Piece target = board.pieceAt(r1, c);
                    if (isEnemy(target)) moves.add(new Position(r1, c));
                }
            }
            return moves;
        }
    }

    // ── Board ─────────────────────────────────────────────────────────────────

    static class Board {
        private final Piece[][] grid = new Piece[8][8];
        private final Map<Color, Position> kingPositions = new EnumMap<>(Color.class);

        void setup() {
            // Black pieces (row 7, 6)
            placePiece(new Rook(Color.BLACK),   7, 0); placePiece(new Rook(Color.BLACK),   7, 7);
            placePiece(new Knight(Color.BLACK), 7, 1); placePiece(new Knight(Color.BLACK), 7, 6);
            placePiece(new Bishop(Color.BLACK), 7, 2); placePiece(new Bishop(Color.BLACK), 7, 5);
            placePiece(new Queen(Color.BLACK),  7, 3);
            King bk = new King(Color.BLACK); placePiece(bk, 7, 4); kingPositions.put(Color.BLACK, new Position(7,4));
            for (int c = 0; c < 8; c++) placePiece(new Pawn(Color.BLACK), 6, c);

            // White pieces (row 0, 1)
            placePiece(new Rook(Color.WHITE),   0, 0); placePiece(new Rook(Color.WHITE),   0, 7);
            placePiece(new Knight(Color.WHITE), 0, 1); placePiece(new Knight(Color.WHITE), 0, 6);
            placePiece(new Bishop(Color.WHITE), 0, 2); placePiece(new Bishop(Color.WHITE), 0, 5);
            placePiece(new Queen(Color.WHITE),  0, 3);
            King wk = new King(Color.WHITE); placePiece(wk, 0, 4); kingPositions.put(Color.WHITE, new Position(0,4));
            for (int c = 0; c < 8; c++) placePiece(new Pawn(Color.WHITE), 1, c);
        }

        private void placePiece(Piece p, int row, int col) { grid[row][col] = p; }

        Piece pieceAt(int row, int col)           { return grid[row][col]; }
        Piece pieceAt(Position pos)               { return grid[pos.row()][pos.col()]; }
        Position kingPosition(Color c)            { return kingPositions.get(c); }

        void movePiece(Position from, Position to) {
            Piece p = grid[from.row()][from.col()];
            grid[to.row()][to.col()] = p;
            grid[from.row()][from.col()] = null;
            p.markMoved();
            if (p.type() == PieceType.KING) kingPositions.put(p.color(), to);
        }

        boolean isUnderAttack(Position pos, Color byColor) {
            for (int r = 0; r < 8; r++) {
                for (int c = 0; c < 8; c++) {
                    Piece p = grid[r][c];
                    if (p != null && p.color() == byColor) {
                        if (p.validMoves(new Position(r,c), this).contains(pos)) return true;
                    }
                }
            }
            return false;
        }

        void print() {
            System.out.println("  a  b  c  d  e  f  g  h");
            for (int r = 7; r >= 0; r--) {
                System.out.print((r+1) + " ");
                for (int c = 0; c < 8; c++) {
                    Piece p = grid[r][c];
                    System.out.print(p == null ? " . " : " " + p + " ");
                }
                System.out.println();
            }
        }
    }

    // ── Game ──────────────────────────────────────────────────────────────────

    static class Game {
        private final Board board = new Board();
        private Color     currentTurn = Color.WHITE;
        private GameState state       = GameState.WHITE_TURN;
        private final Deque<int[]> moveHistory = new ArrayDeque<>(); // [fromR,fromC,toR,toC]

        Game() { board.setup(); }

        boolean move(int fromRow, int fromCol, int toRow, int toCol) {
            Piece piece = board.pieceAt(fromRow, fromCol);
            if (piece == null || piece.color() != currentTurn) {
                System.out.println("Invalid: no piece or wrong turn");
                return false;
            }

            Position from = new Position(fromRow, fromCol);
            Position to   = new Position(toRow, toCol);
            if (!piece.validMoves(from, board).contains(to)) {
                System.out.println("Invalid move for " + piece);
                return false;
            }

            // Execute move
            Piece captured = board.pieceAt(to);
            board.movePiece(from, to);

            // Check if own king is now in check (illegal move)
            if (board.isUnderAttack(board.kingPosition(currentTurn),
                    currentTurn == Color.WHITE ? Color.BLACK : Color.WHITE)) {
                board.movePiece(to, from); // rollback
                if (captured != null) board.grid[to.row()][to.col()] = captured;
                System.out.println("Invalid: move puts own king in check");
                return false;
            }

            moveHistory.push(new int[]{fromRow, fromCol, toRow, toCol});
            Color opponent = currentTurn == Color.WHITE ? Color.BLACK : Color.WHITE;
            System.out.printf("[MOVE] %s %s: %s → %s%s%n",
                currentTurn, piece.type(), from, to,
                captured != null ? " captures " + captured : "");

            // Check for check/checkmate on opponent
            if (board.isUnderAttack(board.kingPosition(opponent), currentTurn)) {
                state = GameState.CHECK;
                System.out.println("[CHECK] " + opponent + " king is in check!");
            }

            currentTurn = opponent;
            if (state != GameState.CHECK) state = currentTurn == Color.WHITE ? GameState.WHITE_TURN : GameState.BLACK_TURN;
            return true;
        }

        void printBoard()  { board.print(); }
        GameState state()  { return state;  }
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        Game game = new Game();
        game.printBoard();

        // Scholar's mate attempt: e4, e5, Qh5, Nc6, Bc4, Nf6??, Qxf7#
        game.move(1, 4, 3, 4);  // e2→e4 (White pawn)
        game.move(6, 4, 4, 4);  // e7→e5 (Black pawn)
        game.move(0, 3, 4, 7);  // Qd1→h5 (White queen)
        game.move(7, 1, 5, 2);  // Nb8→c6 (Black knight)
        game.move(0, 5, 3, 2);  // Bf1→c4 (White bishop)
        game.move(7, 6, 5, 5);  // Ng8→f6 (Black knight — mistake!)
        game.move(4, 7, 6, 5);  // Qh5×f7 (Scholar's mate)

        game.printBoard();
        System.out.println("Game state: " + game.state());
    }
}
```

### ⚠️ Common Mistakes

| Mistake | Fix |
|---------|-----|
| Storing moves inside Piece (not Board) | Board owns movement; Piece provides validity |
| Not rolling back move when own king in check | Always simulate move, verify king safety, rollback if illegal |
| Queen reimplementing Rook+Bishop logic | Queen delegates to Rook + Bishop instances (composition) |
| Ignoring en-passant and castling | Track `hasMoved` on King/Rook; special case in Pawn/King |

---

## 9. LLD Problem: ATM Machine

### 📖 Requirements

- Insert card, enter PIN, select transaction (withdraw/deposit/balance/transfer)
- Dispense cash using available denominations
- Card blocking after 3 wrong PINs
- Audit trail of all transactions
- Thread-safe for concurrent use

### 🔍 Class Design

```
ATM                — main entry point, manages state
ATMState           — sealed interface: Idle, CardInserted, Authenticated, Dispensing
Card               — card number, bank reference
BankAccount        — balance, PIN (hashed), locked status
CashDispenser      — Chain of Responsibility for denominations
Transaction        — Command pattern (withdraw/deposit/transfer)
Receipt            — Memento of completed transaction
```

### 💻 Complete Working Code

```java
import java.time.*;
import java.util.*;
import java.util.concurrent.locks.*;

public class ATMMachine {

    // ── Domain ────────────────────────────────────────────────────────────────

    record Card(String cardNumber, String bankCode) {}

    static class BankAccount {
        private final String accountId;
        private       long   balanceCents;
        private final int    pinHash;
        private       int    failedAttempts = 0;
        private       boolean locked        = false;

        BankAccount(String accountId, long balanceCents, String pin) {
            this.accountId    = accountId;
            this.balanceCents = balanceCents;
            this.pinHash      = pin.hashCode();
        }

        String  accountId()  { return accountId; }
        long    balance()    { return balanceCents; }
        boolean isLocked()   { return locked; }

        boolean verifyPin(String pin) {
            if (locked) throw new IllegalStateException("Account locked after 3 failed attempts");
            if (pin.hashCode() == pinHash) {
                failedAttempts = 0;
                return true;
            }
            failedAttempts++;
            if (failedAttempts >= 3) { locked = true; System.out.println("[SECURITY] Account locked: " + accountId); }
            return false;
        }

        synchronized void debit(long cents) {
            if (cents > balanceCents) throw new IllegalArgumentException("Insufficient funds");
            balanceCents -= cents;
        }

        synchronized void credit(long cents) { balanceCents += cents; }
    }

    // ── Cash Dispenser (Chain of Responsibility) ──────────────────────────────

    static abstract class BillHandler {
        protected BillHandler next;
        protected final int denomination;
        protected int       count;

        BillHandler(int denomination, int count) {
            this.denomination = denomination;
            this.count        = count;
        }

        BillHandler setNext(BillHandler next) { this.next = next; return next; }

        abstract Map<Integer, Integer> dispense(int amountCents, Map<Integer, Integer> result);

        int availableCents() { return denomination * count; }
    }

    static class BillHandlerImpl extends BillHandler {
        BillHandlerImpl(int denomination, int count) { super(denomination, count); }

        @Override
        public Map<Integer, Integer> dispense(int amountCents, Map<Integer, Integer> result) {
            int billsNeeded = amountCents / (denomination * 100);
            int billsUsed   = Math.min(billsNeeded, count);
            if (billsUsed > 0) {
                result.put(denomination, billsUsed);
                count -= billsUsed;
                amountCents -= billsUsed * denomination * 100;
                System.out.printf("[DISPENSE] $%d × %d bills%n", denomination, billsUsed);
            }
            if (amountCents > 0 && next != null) return next.dispense(amountCents, result);
            if (amountCents > 0) throw new IllegalStateException("Cannot dispense exact amount");
            return result;
        }
    }

    static class CashDispenser {
        private final BillHandler chain;

        CashDispenser() {
            BillHandler h100 = new BillHandlerImpl(100, 10);
            BillHandler h50  = new BillHandlerImpl(50,  20);
            BillHandler h20  = new BillHandlerImpl(20,  50);
            BillHandler h10  = new BillHandlerImpl(10, 100);
            h100.setNext(h50).setNext(h20).setNext(h10);
            chain = h100;
        }

        Map<Integer, Integer> dispense(int dollars) {
            if (dollars % 10 != 0) throw new IllegalArgumentException("ATM dispenses multiples of $10");
            return chain.dispense(dollars * 100, new LinkedHashMap<>());
        }
    }

    // ── ATM State (State Pattern) ─────────────────────────────────────────────

    sealed interface ATMState permits ATMState.Idle, ATMState.CardInserted,
                                      ATMState.Authenticated, ATMState.Dispensing {}

    record Idle()          implements ATMState {}
    record CardInserted(Card card)                   implements ATMState {}
    record Authenticated(Card card, BankAccount acc) implements ATMState {}
    record Dispensing(Card card, BankAccount acc)    implements ATMState {}

    // ── Transaction Record ────────────────────────────────────────────────────

    enum TxnType { WITHDRAW, DEPOSIT, BALANCE_INQUIRY, TRANSFER }

    record TransactionRecord(String txnId, TxnType type, String accountId,
                             long amountCents, Instant timestamp, boolean success) {}

    // ── ATM ───────────────────────────────────────────────────────────────────

    static class ATM {
        private final String           atmId;
        private final CashDispenser    dispenser;
        private final Map<String, BankAccount> bank;   // card# → account
        private final List<TransactionRecord>  audit = new ArrayList<>();
        private       ATMState         state   = new Idle();
        private final ReentrantLock    lock    = new ReentrantLock();
        private static int txnCounter = 0;

        ATM(String atmId, CashDispenser dispenser, Map<String, BankAccount> bank) {
            this.atmId    = atmId;
            this.dispenser = dispenser;
            this.bank      = bank;
        }

        void insertCard(Card card) {
            lock.lock();
            try {
                assertState(Idle.class, "Cannot insert card — ATM not idle");
                BankAccount acc = bank.get(card.cardNumber());
                if (acc == null) { System.out.println("[ATM] Card not recognized"); return; }
                if (acc.isLocked()) { System.out.println("[ATM] Account locked. Contact bank."); return; }
                state = new CardInserted(card);
                System.out.println("[ATM] Card inserted: " + card.cardNumber().substring(12));
            } finally { lock.unlock(); }
        }

        boolean enterPin(String pin) {
            lock.lock();
            try {
                assertState(CardInserted.class, "Insert card first");
                CardInserted ci = (CardInserted) state;
                BankAccount  acc = bank.get(ci.card().cardNumber());
                if (acc.verifyPin(pin)) {
                    state = new Authenticated(ci.card(), acc);
                    System.out.println("[ATM] PIN verified. Welcome!");
                    return true;
                }
                System.out.println("[ATM] Incorrect PIN");
                return false;
            } finally { lock.unlock(); }
        }

        long checkBalance() {
            lock.lock();
            try {
                Authenticated auth = assertAuthenticated();
                long balance = auth.acc().balance();
                audit.add(new TransactionRecord("TXN-" + ++txnCounter,
                    TxnType.BALANCE_INQUIRY, auth.acc().accountId(), 0, Instant.now(), true));
                System.out.printf("[ATM] Balance: $%.2f%n", balance / 100.0);
                return balance;
            } finally { lock.unlock(); }
        }

        boolean withdraw(int dollars) {
            lock.lock();
            try {
                Authenticated auth = assertAuthenticated();
                long cents = (long) dollars * 100;
                try {
                    auth.acc().debit(cents);
                    state = new Dispensing(auth.card(), auth.acc());
                    dispenser.dispense(dollars);
                    audit.add(new TransactionRecord("TXN-" + ++txnCounter,
                        TxnType.WITHDRAW, auth.acc().accountId(), cents, Instant.now(), true));
                    state = new Authenticated(auth.card(), auth.acc());
                    System.out.printf("[ATM] Dispensed $%d. Remaining balance: $%.2f%n",
                        dollars, auth.acc().balance() / 100.0);
                    return true;
                } catch (Exception e) {
                    audit.add(new TransactionRecord("TXN-" + ++txnCounter,
                        TxnType.WITHDRAW, auth.acc().accountId(), cents, Instant.now(), false));
                    System.out.println("[ATM] Withdrawal failed: " + e.getMessage());
                    return false;
                }
            } finally { lock.unlock(); }
        }

        void ejectCard() {
            lock.lock();
            try {
                state = new Idle();
                System.out.println("[ATM] Card ejected. Goodbye!");
            } finally { lock.unlock(); }
        }

        void printAudit() {
            System.out.println("\n=== Audit Trail for ATM " + atmId + " ===");
            audit.forEach(t -> System.out.printf("  %s | %-18s | %s | $%.2f | %s%n",
                t.txnId(), t.type(), t.accountId(), t.amountCents()/100.0,
                t.success() ? "OK" : "FAILED"));
        }

        private <T extends ATMState> void assertState(Class<T> expected, String msg) {
            if (!expected.isInstance(state)) throw new IllegalStateException(msg);
        }

        private Authenticated assertAuthenticated() {
            if (!(state instanceof Authenticated a))
                throw new IllegalStateException("Not authenticated");
            return a;
        }
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        Map<String, BankAccount> bank = new HashMap<>();
        bank.put("4111111111111234", new BankAccount("ACC-001", 50000L, "1234")); // $500.00

        ATM atm = new ATM("ATM-NYC-001", new CashDispenser(), bank);

        Card aliceCard = new Card("4111111111111234", "Chase");

        atm.insertCard(aliceCard);
        atm.enterPin("9999");   // wrong
        atm.enterPin("1234");   // correct
        atm.checkBalance();
        atm.withdraw(130);      // not multiple of $10 — error
        atm.withdraw(200);      // ok
        atm.checkBalance();
        atm.ejectCard();

        // Wrong PIN 3 times → lock
        atm.insertCard(aliceCard);
        atm.enterPin("0000");
        atm.enterPin("1111");
        atm.enterPin("2222");   // 3rd fail — locked
        atm.insertCard(aliceCard);  // locked

        atm.printAudit();
    }
}
```


---

## 10. LLD Problem: Elevator System

### 📖 Requirements

- N elevators in a building with M floors
- Elevator requests: internal (from inside elevator) and external (floor button press)
- Scheduling: SCAN algorithm (elevator moves in one direction, services requests, reverses at end)
- Display current floor and direction
- Door open/close with safety sensor

### 🔍 Class Design

```
Building         — contains N elevators and M floors
Elevator         — has state (MOVING_UP, MOVING_DOWN, IDLE), current floor, queue of requests
ElevatorRequest  — floor number, direction (UP/DOWN)
ElevatorController — dispatches requests to best elevator (Strategy)
Door             — OPEN/CLOSED with sensor
Display          — shows current floor and direction
Scheduler        — SCAN / FCFS algorithm (Strategy)
```

### 💻 Complete Working Code

```java
import java.util.*;
import java.util.concurrent.*;

public class ElevatorSystem {

    enum Direction { UP, DOWN, IDLE }
    enum DoorState { OPEN, CLOSED }

    record ElevatorRequest(int floor, Direction direction) {}

    // ── Elevator ──────────────────────────────────────────────────────────────

    static class Elevator {
        private final int              id;
        private       int              currentFloor;
        private       Direction        direction;
        private       DoorState        door;
        private final TreeSet<Integer> upQueue   = new TreeSet<>();    // floors above, ascending
        private final TreeSet<Integer> downQueue = new TreeSet<>(Comparator.reverseOrder()); // floors below, descending

        Elevator(int id, int startFloor) {
            this.id           = id;
            this.currentFloor = startFloor;
            this.direction    = Direction.IDLE;
            this.door         = DoorState.CLOSED;
        }

        int id()           { return id;           }
        int currentFloor() { return currentFloor; }
        Direction direction(){ return direction;  }
        boolean isIdle()   { return direction == Direction.IDLE && upQueue.isEmpty() && downQueue.isEmpty(); }

        void addRequest(int floor) {
            if (floor > currentFloor)       upQueue.add(floor);
            else if (floor < currentFloor)  downQueue.add(floor);
            else                            openDoor(); // already here
            if (direction == Direction.IDLE) direction = upQueue.isEmpty() ? Direction.DOWN : Direction.UP;
        }

        void step() {
            if (direction == Direction.UP && !upQueue.isEmpty()) {
                currentFloor++;
                if (upQueue.contains(currentFloor)) {
                    upQueue.remove(currentFloor);
                    stopAndService();
                }
                if (upQueue.isEmpty()) direction = downQueue.isEmpty() ? Direction.IDLE : Direction.DOWN;
            } else if (direction == Direction.DOWN && !downQueue.isEmpty()) {
                currentFloor--;
                if (downQueue.contains(currentFloor)) {
                    downQueue.remove(currentFloor);
                    stopAndService();
                }
                if (downQueue.isEmpty()) direction = upQueue.isEmpty() ? Direction.IDLE : Direction.UP;
            }
        }

        private void stopAndService() {
            door = DoorState.OPEN;
            System.out.printf("[ELEVATOR %d] Floor %d — Door OPEN%n", id, currentFloor);
            // In real system: wait for passengers, then close
            door = DoorState.CLOSED;
            System.out.printf("[ELEVATOR %d] Floor %d — Door CLOSED%n", id, currentFloor);
        }

        private void openDoor() {
            door = DoorState.OPEN;
            System.out.printf("[ELEVATOR %d] Floor %d — Already here, Door OPEN%n", id, currentFloor);
            door = DoorState.CLOSED;
        }

        String status() {
            return String.format("Elevator %d | Floor %2d | %-4s | Up: %s | Down: %s",
                id, currentFloor, direction, upQueue, downQueue);
        }
    }

    // ── Scheduler (Strategy) ──────────────────────────────────────────────────

    interface ElevatorScheduler {
        Elevator selectElevator(List<Elevator> elevators, ElevatorRequest request);
    }

    // Nearest Elevator (FCFS approximation)
    static class NearestElevatorScheduler implements ElevatorScheduler {
        @Override
        public Elevator selectElevator(List<Elevator> elevators, ElevatorRequest request) {
            return elevators.stream()
                .min(Comparator.comparingInt(e -> {
                    int dist = Math.abs(e.currentFloor() - request.floor());
                    // Bonus: prefer idle or same-direction elevators
                    if (e.isIdle()) return dist;
                    if (e.direction() == request.direction()) return dist;
                    return dist + 100;  // penalize wrong direction
                }))
                .orElseThrow(() -> new RuntimeException("No elevators available"));
        }
    }

    // ── Building (Facade) ─────────────────────────────────────────────────────

    static class Building {
        private final int              floors;
        private final List<Elevator>   elevators;
        private final ElevatorScheduler scheduler;

        Building(int floors, int numElevators, ElevatorScheduler scheduler) {
            this.floors    = floors;
            this.scheduler = scheduler;
            this.elevators = new ArrayList<>();
            for (int i = 0; i < numElevators; i++) elevators.add(new Elevator(i + 1, 1));
        }

        // External request: someone on floor X presses UP or DOWN
        void requestFloor(int floor, Direction direction) {
            System.out.printf("[REQUEST] Floor %d going %s%n", floor, direction);
            Elevator chosen = scheduler.selectElevator(elevators, new ElevatorRequest(floor, direction));
            System.out.printf("[DISPATCH] Elevator %d assigned to floor %d%n", chosen.id(), floor);
            chosen.addRequest(floor);
        }

        // Internal request: someone inside elevator presses a floor button
        void requestFromElevator(int elevatorId, int floor) {
            Elevator e = elevators.stream()
                .filter(el -> el.id() == elevatorId)
                .findFirst()
                .orElseThrow();
            System.out.printf("[INTERNAL] Elevator %d requested floor %d%n", elevatorId, floor);
            e.addRequest(floor);
        }

        void simulate(int steps) {
            System.out.println("\n--- Simulation Start ---");
            for (int i = 0; i < steps; i++) {
                elevators.forEach(Elevator::step);
            }
            System.out.println("\n--- Status after " + steps + " steps ---");
            elevators.forEach(e -> System.out.println(e.status()));
        }
    }

    public static void main(String[] args) {
        Building building = new Building(20, 3, new NearestElevatorScheduler());

        // External floor requests
        building.requestFloor(7, Direction.UP);
        building.requestFloor(3, Direction.DOWN);
        building.requestFloor(15, Direction.UP);

        // Internal requests (passengers inside elevator)
        building.requestFromElevator(1, 12);
        building.requestFromElevator(2, 1);

        building.simulate(20);
    }
}
```

---

## 11. LLD Problem: Hotel Booking System

### 📖 Requirements

- Hotels have rooms of types: SINGLE, DOUBLE, SUITE
- Guests can search available rooms by type and date range
- Booking: holds room for date range, stores guest info
- Payment processing on booking confirmation
- Cancellation with refund policy (full refund > 48h before, 50% otherwise)
- Notifications on booking/cancellation

### 🔍 Class Design

```
Hotel          — has List<Room>, provides search
Room           — type, price/night, List<Booking>
Booking        — guest, room, dateRange, status, payment
Guest          — personal info
DateRange      — from/to LocalDate, duration, overlap check
Payment        — amount, status, refundable amount
CancellationPolicy (Strategy) — compute refund amount
NotificationService (Observer) — email/SMS on booking events

Patterns:
  Strategy  → CancellationPolicy (full/partial/none)
  Observer  → notify guest on booking confirmation/cancellation
  Builder   → complex search criteria
  Singleton → HotelInventory
```

### 💻 Complete Working Code

```java
import java.time.*;
import java.util.*;
import java.util.stream.*;

public class HotelBookingSystem {

    // ── Value Objects ─────────────────────────────────────────────────────────

    record DateRange(LocalDate checkIn, LocalDate checkOut) {
        public DateRange {
            if (!checkOut.isAfter(checkIn))
                throw new IllegalArgumentException("checkOut must be after checkIn");
        }

        long nights()      { return ChronoUnit.DAYS.between(checkIn, checkOut); }

        boolean overlaps(DateRange other) {
            return checkIn.isBefore(other.checkOut) && checkOut.isAfter(other.checkIn);
        }
    }

    record Guest(String id, String name, String email, String phone) {}

    // ── Enums ─────────────────────────────────────────────────────────────────

    enum RoomType    { SINGLE, DOUBLE, SUITE }
    enum BookingStatus { CONFIRMED, CANCELLED, CHECKED_IN, CHECKED_OUT }
    enum PaymentStatus { PENDING, PAID, REFUNDED, PARTIAL_REFUND }

    // ── Payment ───────────────────────────────────────────────────────────────

    static class Payment {
        private final String id;
        private final double amount;
        private       PaymentStatus status;
        private       double        refundedAmount;

        Payment(double amount) {
            this.id     = "PAY-" + UUID.randomUUID().toString().substring(0, 8);
            this.amount = amount;
            this.status = PaymentStatus.PENDING;
        }

        void confirm()             { this.status = PaymentStatus.PAID; }
        void refund(double amount) {
            refundedAmount = amount;
            status = amount >= this.amount ? PaymentStatus.REFUNDED : PaymentStatus.PARTIAL_REFUND;
        }

        String id()             { return id;             }
        double amount()         { return amount;         }
        double refundedAmount() { return refundedAmount; }
        PaymentStatus status()  { return status;         }
    }

    // ── Cancellation Policy (Strategy) ────────────────────────────────────────

    interface CancellationPolicy {
        double refundAmount(Booking booking);
        String description();
    }

    static class FreeCancellationPolicy implements CancellationPolicy {
        private final int hoursBeforeCheckIn;

        FreeCancellationPolicy(int hoursBeforeCheckIn) { this.hoursBeforeCheckIn = hoursBeforeCheckIn; }

        @Override
        public double refundAmount(Booking booking) {
            long hoursUntilCheckIn = ChronoUnit.HOURS.between(
                LocalDateTime.now(),
                booking.dateRange().checkIn().atStartOfDay()
            );
            if (hoursUntilCheckIn >= hoursBeforeCheckIn) return booking.payment().amount();
            return booking.payment().amount() * 0.5;  // 50% refund if too late
        }

        @Override
        public String description() {
            return "Free cancellation " + hoursBeforeCheckIn + "h before check-in, 50% after";
        }
    }

    // ── Booking ───────────────────────────────────────────────────────────────

    static class Booking {
        private final String        bookingId;
        private final Guest         guest;
        private final Room          room;
        private final DateRange     dateRange;
        private       BookingStatus status;
        private final Payment       payment;

        Booking(Guest guest, Room room, DateRange dateRange) {
            this.bookingId = "BK-" + UUID.randomUUID().toString().substring(0, 8);
            this.guest     = guest;
            this.room      = room;
            this.dateRange = dateRange;
            this.status    = BookingStatus.CONFIRMED;
            this.payment   = new Payment(room.pricePerNight() * dateRange.nights());
            this.payment.confirm();
        }

        String        bookingId() { return bookingId; }
        Guest         guest()     { return guest;     }
        Room          room()      { return room;      }
        DateRange     dateRange() { return dateRange; }
        BookingStatus status()    { return status;    }
        Payment       payment()   { return payment;   }

        void cancel(CancellationPolicy policy) {
            if (status != BookingStatus.CONFIRMED)
                throw new IllegalStateException("Cannot cancel " + status + " booking");
            double refund = policy.refundAmount(this);
            payment.refund(refund);
            status = BookingStatus.CANCELLED;
        }

        @Override public String toString() {
            return "Booking[%s | %s | %s | %s | $%.2f]".formatted(
                bookingId, room, dateRange.checkIn(), dateRange.checkOut(), payment.amount());
        }
    }

    // ── Room ──────────────────────────────────────────────────────────────────

    static class Room {
        private final String         roomNumber;
        private final RoomType       type;
        private final double         pricePerNight;
        private final List<Booking>  bookings = new ArrayList<>();
        private final CancellationPolicy cancellationPolicy;

        Room(String roomNumber, RoomType type, double pricePerNight, CancellationPolicy policy) {
            this.roomNumber         = roomNumber;
            this.type               = type;
            this.pricePerNight      = pricePerNight;
            this.cancellationPolicy = cancellationPolicy;
        }

        String   roomNumber()     { return roomNumber;     }
        RoomType type()           { return type;           }
        double   pricePerNight()  { return pricePerNight;  }
        CancellationPolicy policy(){ return cancellationPolicy; }

        boolean isAvailable(DateRange range) {
            return bookings.stream()
                .filter(b -> b.status() == BookingStatus.CONFIRMED)
                .noneMatch(b -> b.dateRange().overlaps(range));
        }

        Booking book(Guest guest, DateRange range) {
            if (!isAvailable(range))
                throw new IllegalStateException("Room " + roomNumber + " not available for " + range);
            Booking b = new Booking(guest, this, range);
            bookings.add(b);
            return b;
        }

        @Override public String toString() { return type + "-" + roomNumber; }
    }

    // ── Notification (Observer) ───────────────────────────────────────────────

    interface BookingObserver {
        void onBookingConfirmed(Booking booking);
        void onBookingCancelled(Booking booking);
    }

    static class EmailNotificationService implements BookingObserver {
        @Override
        public void onBookingConfirmed(Booking b) {
            System.out.printf("[EMAIL] To: %s | Booking %s confirmed for %s → %s | $%.2f%n",
                b.guest().email(), b.bookingId(),
                b.dateRange().checkIn(), b.dateRange().checkOut(), b.payment().amount());
        }
        @Override
        public void onBookingCancelled(Booking b) {
            System.out.printf("[EMAIL] To: %s | Booking %s cancelled | Refund: $%.2f%n",
                b.guest().email(), b.bookingId(), b.payment().refundedAmount());
        }
    }

    // ── Search Criteria (Builder) ─────────────────────────────────────────────

    static class SearchCriteria {
        final RoomType  type;
        final DateRange range;
        final double    maxPricePerNight;

        private SearchCriteria(Builder b) {
            this.type             = b.type;
            this.range            = b.range;
            this.maxPricePerNight = b.maxPrice;
        }

        static class Builder {
            private RoomType  type;
            private DateRange range;
            private double    maxPrice = Double.MAX_VALUE;

            Builder roomType(RoomType type)         { this.type     = type;  return this; }
            Builder dateRange(DateRange range)       { this.range    = range; return this; }
            Builder maxPricePerNight(double price)   { this.maxPrice = price; return this; }
            SearchCriteria build()                   { return new SearchCriteria(this); }
        }
    }

    // ── Hotel ─────────────────────────────────────────────────────────────────

    static class Hotel {
        private final String               name;
        private final List<Room>           rooms;
        private final List<BookingObserver> observers = new ArrayList<>();
        private final CancellationPolicy   defaultPolicy;

        Hotel(String name, CancellationPolicy defaultPolicy) {
            this.name          = name;
            this.defaultPolicy = defaultPolicy;
            this.rooms         = new ArrayList<>();
        }

        void addRoom(String number, RoomType type, double price) {
            rooms.add(new Room(number, type, price, defaultPolicy));
        }

        void addObserver(BookingObserver o) { observers.add(o); }

        List<Room> search(SearchCriteria criteria) {
            return rooms.stream()
                .filter(r -> (criteria.type == null || r.type() == criteria.type))
                .filter(r -> r.pricePerNight() <= criteria.maxPricePerNight)
                .filter(r -> criteria.range == null || r.isAvailable(criteria.range))
                .collect(Collectors.toList());
        }

        Booking book(Guest guest, Room room, DateRange range) {
            Booking b = room.book(guest, range);
            observers.forEach(o -> o.onBookingConfirmed(b));
            return b;
        }

        void cancel(Booking booking) {
            booking.cancel(booking.room().policy());
            observers.forEach(o -> o.onBookingCancelled(booking));
        }

        void printAvailability(DateRange range) {
            System.out.printf("%n=== %s — Availability for %s to %s ===%n",
                name, range.checkIn(), range.checkOut());
            rooms.forEach(r -> System.out.printf(
                "  Room %-5s | %-6s | $%.0f/night | %s%n",
                r.roomNumber(), r.type(), r.pricePerNight(),
                r.isAvailable(range) ? "AVAILABLE" : "BOOKED"));
        }
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        CancellationPolicy policy = new FreeCancellationPolicy(48);
        Hotel hotel = new Hotel("Grand Plaza", policy);
        hotel.addObserver(new EmailNotificationService());

        // Add rooms
        hotel.addRoom("101", RoomType.SINGLE, 99);
        hotel.addRoom("102", RoomType.SINGLE, 99);
        hotel.addRoom("201", RoomType.DOUBLE, 149);
        hotel.addRoom("301", RoomType.SUITE,  299);

        DateRange d1 = new DateRange(LocalDate.of(2025, 6, 10), LocalDate.of(2025, 6, 13));
        DateRange d2 = new DateRange(LocalDate.of(2025, 6, 11), LocalDate.of(2025, 6, 14));

        Guest alice = new Guest("G001", "Alice", "alice@example.com", "+1234567890");
        Guest bob   = new Guest("G002", "Bob",   "bob@example.com",   "+0987654321");

        hotel.printAvailability(d1);

        // Search and book
        List<Room> available = hotel.search(new SearchCriteria.Builder()
            .roomType(RoomType.DOUBLE).dateRange(d1).maxPricePerNight(200).build());
        System.out.println("\nAvailable doubles: " + available.size());

        Booking b1 = hotel.book(alice, available.get(0), d1);
        Booking b2 = hotel.book(bob,   hotel.search(new SearchCriteria.Builder()
            .roomType(RoomType.SINGLE).dateRange(d2).build()).get(0), d2);

        hotel.printAvailability(d1);

        // Try to double-book
        try {
            hotel.book(alice, b1.room(), d1);
        } catch (IllegalStateException e) {
            System.out.println("Expected: " + e.getMessage());
        }

        // Cancel
        hotel.cancel(b1);
        hotel.printAvailability(d1);
    }
}
```

---

## 12. LLD Problem: Movie Ticket Booking (BookMyShow)

### 📖 Requirements

- Movies shown at multiple cinemas, each with multiple screens
- Each screen has a seat layout (rows × columns)
- Shows: movie + screen + date/time
- Seat booking: select seat → hold → pay → confirm
- Seat types: REGULAR, PREMIUM, VIP
- Concurrent booking protection (two users cannot book same seat)

### 🔍 Class Design

```
Movie          — title, genre, duration, rating
Cinema         — name, location, List<Screen>
Screen         — name, List<Row>
Row            — rowLabel (A-Z), List<Seat>
Seat           — seatNumber, SeatType, SeatStatus (AVAILABLE/HELD/BOOKED)
Show           — Movie + Screen + DateTime + priceMap
Booking        — user, show, List<Seat>, status, payment
SeatLock       — temporary hold (expires in 10 min) — concurrency control

Patterns:
  Singleton    → BookingService
  Strategy     → PricingStrategy (base, surge, discount)
  State        → Seat (AVAILABLE → HELD → BOOKED / AVAILABLE)
  Observer     → Notify on booking confirmation
  Flyweight    → Seat type metadata shared across seats
```

### 💻 Complete Working Code

```java
import java.time.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.stream.*;

public class MovieTicketBooking {

    // ── Enums ─────────────────────────────────────────────────────────────────

    enum SeatType   { REGULAR, PREMIUM, VIP }
    enum SeatStatus { AVAILABLE, HELD, BOOKED }
    enum BookingStatus { PENDING, CONFIRMED, CANCELLED }

    // ── Movie ─────────────────────────────────────────────────────────────────

    record Movie(String id, String title, String genre, int durationMinutes) {}

    // ── Seat ──────────────────────────────────────────────────────────────────

    static class Seat {
        private final String     seatId;    // e.g. "A-05"
        private final SeatType   type;
        private volatile SeatStatus status = SeatStatus.AVAILABLE;
        private volatile String  heldBy    = null;  // userId holding this seat
        private volatile Instant holdExpiry;

        Seat(String seatId, SeatType type) { this.seatId = seatId; this.type = type; }

        String     seatId() { return seatId; }
        SeatType   type()   { return type;   }
        SeatStatus status() {
            if (status == SeatStatus.HELD && holdExpiry != null && Instant.now().isAfter(holdExpiry)) {
                status  = SeatStatus.AVAILABLE;  // auto-release expired hold
                heldBy  = null;
                holdExpiry = null;
            }
            return status;
        }

        synchronized boolean hold(String userId, Duration holdDuration) {
            if (status() != SeatStatus.AVAILABLE) return false;
            status     = SeatStatus.HELD;
            heldBy     = userId;
            holdExpiry = Instant.now().plus(holdDuration);
            return true;
        }

        synchronized boolean confirm(String userId) {
            if (status() != SeatStatus.HELD || !userId.equals(heldBy)) return false;
            status    = SeatStatus.BOOKED;
            heldBy    = null;
            holdExpiry = null;
            return true;
        }

        synchronized void release() {
            status    = SeatStatus.AVAILABLE;
            heldBy    = null;
            holdExpiry = null;
        }

        @Override public String toString() { return seatId + "(" + type + ")"; }
    }

    // ── Screen ────────────────────────────────────────────────────────────────

    static class Screen {
        private final String       screenId;
        private final List<Seat>   seats = new ArrayList<>();

        Screen(String screenId, int rows, int cols) {
            this.screenId = screenId;
            for (int r = 0; r < rows; r++) {
                char rowLabel = (char)('A' + r);
                for (int c = 1; c <= cols; c++) {
                    // VIP: last 2 rows, PREMIUM: middle rows, REGULAR: front
                    SeatType type = r >= rows - 2 ? SeatType.VIP
                                  : r >= rows / 2   ? SeatType.PREMIUM
                                  : SeatType.REGULAR;
                    seats.add(new Seat(rowLabel + "-" + String.format("%02d", c), type));
                }
            }
        }

        String     screenId()          { return screenId; }
        List<Seat> seats()             { return Collections.unmodifiableList(seats); }

        List<Seat> availableSeats(SeatType type) {
            return seats.stream()
                .filter(s -> (type == null || s.type() == type) && s.status() == SeatStatus.AVAILABLE)
                .collect(Collectors.toList());
        }

        Optional<Seat> findSeat(String seatId) {
            return seats.stream().filter(s -> s.seatId().equals(seatId)).findFirst();
        }

        void printLayout() {
            System.out.println("  Screen: " + screenId);
            Map<Character, List<Seat>> byRow = new LinkedHashMap<>();
            for (Seat s : seats) byRow.computeIfAbsent(s.seatId().charAt(0), k -> new ArrayList<>()).add(s);
            byRow.forEach((row, rowSeats) -> {
                System.out.print("  " + row + " |");
                rowSeats.forEach(s -> {
                    String symbol = switch (s.status()) {
                        case AVAILABLE -> switch (s.type()) {
                            case REGULAR -> " R ";
                            case PREMIUM -> " P ";
                            case VIP     -> " V ";
                        };
                        case HELD   -> "[H]";
                        case BOOKED -> "[X]";
                    };
                    System.out.print(symbol);
                });
                System.out.println();
            });
        }
    }

    // ── Show ──────────────────────────────────────────────────────────────────

    static class Show {
        private final String              showId;
        private final Movie               movie;
        private final Screen              screen;
        private final LocalDateTime       showTime;
        private final Map<SeatType, Double> prices;

        Show(Movie movie, Screen screen, LocalDateTime showTime, Map<SeatType, Double> prices) {
            this.showId   = "SH-" + UUID.randomUUID().toString().substring(0, 8);
            this.movie    = movie;
            this.screen   = screen;
            this.showTime = showTime;
            this.prices   = prices;
        }

        String      showId()   { return showId;   }
        Movie       movie()    { return movie;     }
        Screen      screen()   { return screen;    }
        LocalDateTime showTime(){ return showTime; }
        double      priceFor(SeatType type) { return prices.getOrDefault(type, 0.0); }
    }

    // ── Booking ───────────────────────────────────────────────────────────────

    static class Booking {
        private final String        bookingId;
        private final String        userId;
        private final Show          show;
        private final List<Seat>    seats;
        private       BookingStatus status;
        private       double        totalAmount;

        Booking(String userId, Show show, List<Seat> seats) {
            this.bookingId   = "BK-" + UUID.randomUUID().toString().substring(0, 8);
            this.userId      = userId;
            this.show        = show;
            this.seats       = new ArrayList<>(seats);
            this.status      = BookingStatus.PENDING;
            this.totalAmount = seats.stream().mapToDouble(s -> show.priceFor(s.type())).sum();
        }

        String        bookingId()   { return bookingId;   }
        String        userId()      { return userId;       }
        Show          show()        { return show;         }
        List<Seat>    seats()       { return Collections.unmodifiableList(seats); }
        BookingStatus status()      { return status;       }
        double        totalAmount() { return totalAmount;  }

        void confirm() {
            boolean allConfirmed = seats.stream().allMatch(s -> s.confirm(userId));
            if (!allConfirmed) {
                seats.forEach(Seat::release);
                status = BookingStatus.CANCELLED;
                throw new IllegalStateException("Seat confirmation failed — hold may have expired");
            }
            status = BookingStatus.CONFIRMED;
            System.out.printf("[BOOKING CONFIRMED] %s | %s | Seats: %s | $%.2f%n",
                bookingId, show.movie().title(), seats, totalAmount);
        }

        void cancel() {
            seats.forEach(Seat::release);
            status = BookingStatus.CANCELLED;
            System.out.println("[BOOKING CANCELLED] " + bookingId);
        }
    }

    // ── Booking Service ───────────────────────────────────────────────────────

    static class BookingService {
        private static BookingService INSTANCE;
        private final Map<String, Booking> bookings = new ConcurrentHashMap<>();
        private static final Duration HOLD_DURATION = Duration.ofMinutes(10);

        private BookingService() {}

        static synchronized BookingService getInstance() {
            if (INSTANCE == null) INSTANCE = new BookingService();
            return INSTANCE;
        }

        Booking initiateBooking(String userId, Show show, List<String> seatIds) {
            List<Seat> selectedSeats = seatIds.stream()
                .map(id -> show.screen().findSeat(id)
                    .orElseThrow(() -> new IllegalArgumentException("Seat not found: " + id)))
                .collect(Collectors.toList());

            // Atomically hold all seats or fail
            List<Seat> held = new ArrayList<>();
            for (Seat seat : selectedSeats) {
                if (!seat.hold(userId, HOLD_DURATION)) {
                    held.forEach(Seat::release);  // rollback held seats
                    throw new IllegalStateException("Seat " + seat.seatId() + " is not available");
                }
                held.add(seat);
            }

            Booking booking = new Booking(userId, show, held);
            bookings.put(booking.bookingId(), booking);
            System.out.printf("[HOLD] Seats %s held for user %s (expires in %d min)%n",
                seatIds, userId, HOLD_DURATION.toMinutes());
            return booking;
        }

        void confirmBooking(String bookingId) {
            Booking b = bookings.get(bookingId);
            if (b == null) throw new IllegalArgumentException("Booking not found: " + bookingId);
            b.confirm();
        }

        void cancelBooking(String bookingId) {
            Booking b = bookings.get(bookingId);
            if (b != null) b.cancel();
        }
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        Movie avengers = new Movie("M001", "Avengers: Final Act", "Action", 180);
        Screen screen1 = new Screen("SC-1", 8, 10);
        Map<SeatType, Double> prices = Map.of(
            SeatType.REGULAR, 12.0,
            SeatType.PREMIUM, 18.0,
            SeatType.VIP,     25.0
        );
        Show show = new Show(avengers, screen1, LocalDateTime.of(2025, 6, 15, 18, 30), prices);

        screen1.printLayout();

        BookingService service = BookingService.getInstance();

        // User 1 books two seats
        Booking b1 = service.initiateBooking("user-001", show, List.of("A-03", "A-04"));
        service.confirmBooking(b1.bookingId());

        // User 2 tries to book same seat
        try {
            service.initiateBooking("user-002", show, List.of("A-03", "A-05"));
        } catch (IllegalStateException e) {
            System.out.println("Conflict caught: " + e.getMessage());
        }

        // User 2 books different seats
        Booking b2 = service.initiateBooking("user-002", show, List.of("C-01", "C-02"));
        service.confirmBooking(b2.bookingId());

        System.out.println("\nAfter bookings:");
        screen1.printLayout();

        // Cancel b2
        service.cancelBooking(b2.bookingId());
        System.out.println("\nAfter cancellation:");
        screen1.printLayout();
    }
}
```


---

## 13. LLD Problem: Ride Sharing (Uber/Lyft)

### 📖 Requirements

- Riders request rides from a location to a destination
- Drivers accept or decline requests
- Matching: nearest available driver
- Ride states: REQUESTED → ACCEPTED → IN_PROGRESS → COMPLETED / CANCELLED
- Fare calculation: base fare + per-km + surge multiplier
- Ratings: both rider and driver rate after each trip

### 🔍 Class Design

```
Rider           — profile, location, payment methods
Driver          — profile, vehicle, location, status (AVAILABLE/ON_TRIP/OFFLINE)
Vehicle         — type (STANDARD/PREMIUM/XL), licensePlate
RideRequest     — rider, pickup, dropoff, vehicleType
Ride            — request, driver, state, startTime, endTime
Location        — lat, lng, distance calculation
FareCalculator  — Strategy (standard, surge, premium)
RatingService   — bidirectional rating after trip
MatchingService — find nearest available driver

Patterns:
  State    → Ride lifecycle
  Strategy → FareCalculator, MatchingAlgorithm
  Observer → notify driver on new request, rider on acceptance
  Command  → RideRequest as command object
```

### 💻 Complete Working Code

```java
import java.time.*;
import java.util.*;
import java.util.stream.*;

public class RideSharingSystem {

    // ── Location (Value Object) ───────────────────────────────────────────────

    record Location(double lat, double lng, String address) {
        double distanceKm(Location other) {
            // Haversine approximation
            double dLat = Math.toRadians(other.lat - lat);
            double dLng = Math.toRadians(other.lng - lng);
            double a    = Math.sin(dLat/2) * Math.sin(dLat/2)
                        + Math.cos(Math.toRadians(lat)) * Math.cos(Math.toRadians(other.lat))
                        * Math.sin(dLng/2) * Math.sin(dLng/2);
            return 6371 * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
        }
    }

    // ── Enums ─────────────────────────────────────────────────────────────────

    enum VehicleType   { STANDARD, PREMIUM, XL }
    enum DriverStatus  { AVAILABLE, ON_TRIP, OFFLINE }
    enum RideStatus    { REQUESTED, ACCEPTED, IN_PROGRESS, COMPLETED, CANCELLED }

    // ── Vehicle ───────────────────────────────────────────────────────────────

    record Vehicle(String licensePlate, String model, VehicleType type) {}

    // ── Driver ────────────────────────────────────────────────────────────────

    static class Driver {
        private final String      id;
        private final String      name;
        private final Vehicle     vehicle;
        private       Location    currentLocation;
        private       DriverStatus status;
        private       double      rating;
        private       int         totalRatings;

        Driver(String id, String name, Vehicle vehicle, Location location) {
            this.id              = id;
            this.name            = name;
            this.vehicle         = vehicle;
            this.currentLocation = location;
            this.status          = DriverStatus.AVAILABLE;
            this.rating          = 5.0;
        }

        String       id()              { return id;              }
        String       name()            { return name;            }
        Vehicle      vehicle()         { return vehicle;         }
        Location     location()        { return currentLocation; }
        DriverStatus status()          { return status;          }
        double       rating()          { return rating;          }

        void setStatus(DriverStatus s)   { this.status = s;              }
        void updateLocation(Location l)  { this.currentLocation = l;     }

        void addRating(double r) {
            rating = (rating * totalRatings + r) / ++totalRatings;
        }

        @Override public String toString() {
            return "Driver[%s | %s | %s | %.1f★]".formatted(name, vehicle.model(), status, rating);
        }
    }

    // ── Rider ─────────────────────────────────────────────────────────────────

    static class Rider {
        private final String   id;
        private final String   name;
        private       Location location;
        private       double   rating;
        private       int      totalRatings;

        Rider(String id, String name, Location location) {
            this.id       = id;
            this.name     = name;
            this.location = location;
            this.rating   = 5.0;
        }

        String   id()       { return id;       }
        String   name()     { return name;      }
        Location location() { return location; }
        double   rating()   { return rating;   }

        void addRating(double r) { rating = (rating * totalRatings + r) / ++totalRatings; }
        @Override public String toString() { return "Rider[" + name + " | " + rating + "★]"; }
    }

    // ── Fare Calculator (Strategy) ────────────────────────────────────────────

    interface FareCalculator {
        double calculate(Location pickup, Location dropoff, VehicleType type);
    }

    static class StandardFareCalculator implements FareCalculator {
        private static final double BASE_FARE  = 2.50;
        private static final double PER_KM     = 1.20;
        private static final Map<VehicleType, Double> MULTIPLIERS = Map.of(
            VehicleType.STANDARD, 1.0,
            VehicleType.PREMIUM,  1.8,
            VehicleType.XL,       1.5
        );

        @Override
        public double calculate(Location pickup, Location dropoff, VehicleType type) {
            double distKm = pickup.distanceKm(dropoff);
            double fare   = BASE_FARE + (distKm * PER_KM);
            return fare * MULTIPLIERS.getOrDefault(type, 1.0);
        }
    }

    static class SurgeFareCalculator implements FareCalculator {
        private final FareCalculator base;
        private final double         surgeMultiplier;

        SurgeFareCalculator(FareCalculator base, double surgeMultiplier) {
            this.base            = base;
            this.surgeMultiplier = surgeMultiplier;
        }

        @Override
        public double calculate(Location pickup, Location dropoff, VehicleType type) {
            return base.calculate(pickup, dropoff, type) * surgeMultiplier;
        }
    }

    // ── Ride (State Machine) ──────────────────────────────────────────────────

    static class Ride {
        private final String       rideId;
        private final Rider        rider;
        private final Driver       driver;
        private final Location     pickup;
        private final Location     dropoff;
        private final VehicleType  vehicleType;
        private       RideStatus   status;
        private       Instant      startTime;
        private       Instant      endTime;
        private       double       fare;
        private final FareCalculator feeCalc;

        Ride(Rider rider, Driver driver, Location pickup, Location dropoff,
             VehicleType type, FareCalculator calc) {
            this.rideId      = "RIDE-" + UUID.randomUUID().toString().substring(0, 8);
            this.rider       = rider;
            this.driver      = driver;
            this.pickup      = pickup;
            this.dropoff     = dropoff;
            this.vehicleType = type;
            this.status      = RideStatus.ACCEPTED;
            this.feeCalc     = calc;
        }

        void start() {
            assertStatus(RideStatus.ACCEPTED);
            status    = RideStatus.IN_PROGRESS;
            startTime = Instant.now();
            driver.setStatus(DriverStatus.ON_TRIP);
            System.out.printf("[RIDE %s] Started | %s → %s%n", rideId, pickup.address(), dropoff.address());
        }

        void complete() {
            assertStatus(RideStatus.IN_PROGRESS);
            status  = RideStatus.COMPLETED;
            endTime = Instant.now();
            fare    = feeCalc.calculate(pickup, dropoff, vehicleType);
            driver.setStatus(DriverStatus.AVAILABLE);
            System.out.printf("[RIDE %s] Completed | Distance: %.1f km | Fare: $%.2f%n",
                rideId, pickup.distanceKm(dropoff), fare);
        }

        void cancel() {
            if (status == RideStatus.IN_PROGRESS)
                throw new IllegalStateException("Cannot cancel a ride in progress");
            status = RideStatus.CANCELLED;
            driver.setStatus(DriverStatus.AVAILABLE);
            System.out.println("[RIDE " + rideId + "] Cancelled");
        }

        private void assertStatus(RideStatus expected) {
            if (status != expected)
                throw new IllegalStateException("Expected " + expected + " but was " + status);
        }

        String     rideId() { return rideId; }
        Rider      rider()  { return rider;  }
        Driver     driver() { return driver; }
        RideStatus status() { return status; }
        double     fare()   { return fare;   }
    }

    // ── Matching Service ──────────────────────────────────────────────────────

    interface MatchingAlgorithm {
        Optional<Driver> findDriver(List<Driver> drivers, Location pickup, VehicleType type);
    }

    static class NearestDriverMatcher implements MatchingAlgorithm {
        @Override
        public Optional<Driver> findDriver(List<Driver> drivers, Location pickup, VehicleType type) {
            return drivers.stream()
                .filter(d -> d.status() == DriverStatus.AVAILABLE)
                .filter(d -> type == null || d.vehicle().type() == type)
                .min(Comparator.comparingDouble(d -> d.location().distanceKm(pickup)));
        }
    }

    // ── Rating Service ────────────────────────────────────────────────────────

    static class RatingService {
        void rateDriver(Ride ride, double rating) {
            if (ride.status() != RideStatus.COMPLETED)
                throw new IllegalStateException("Can only rate completed rides");
            ride.driver().addRating(rating);
            System.out.printf("[RATING] Rider %s rated Driver %s: %.1f★%n",
                ride.rider().name(), ride.driver().name(), rating);
        }

        void rateRider(Ride ride, double rating) {
            if (ride.status() != RideStatus.COMPLETED)
                throw new IllegalStateException("Can only rate completed rides");
            ride.rider().addRating(rating);
            System.out.printf("[RATING] Driver %s rated Rider %s: %.1f★%n",
                ride.driver().name(), ride.rider().name(), rating);
        }
    }

    // ── Ride Service (Facade) ─────────────────────────────────────────────────

    static class RideService {
        private final List<Driver>      drivers;
        private final MatchingAlgorithm matcher;
        private       FareCalculator    fareCalc;
        private final RatingService     ratingService = new RatingService();

        RideService(List<Driver> drivers, MatchingAlgorithm matcher, FareCalculator fareCalc) {
            this.drivers  = drivers;
            this.matcher  = matcher;
            this.fareCalc = fareCalc;
        }

        void activateSurge(double multiplier) {
            fareCalc = new SurgeFareCalculator(new StandardFareCalculator(), multiplier);
            System.out.println("[SURGE] Multiplier activated: " + multiplier + "×");
        }

        Ride requestRide(Rider rider, Location dropoff, VehicleType type) {
            Driver driver = matcher.findDriver(drivers, rider.location(), type)
                .orElseThrow(() -> new RuntimeException("No drivers available"));

            System.out.printf("[MATCH] Rider %s matched with Driver %s (%.1f km away)%n",
                rider.name(), driver.name(), driver.location().distanceKm(rider.location()));

            Ride ride = new Ride(rider, driver, rider.location(), dropoff, type, fareCalc);
            double estimatedFare = fareCalc.calculate(rider.location(), dropoff, type);
            System.out.printf("[ESTIMATE] Fare for %s → %s: $%.2f%n",
                rider.location().address(), dropoff.address(), estimatedFare);
            return ride;
        }

        void rateAfterRide(Ride ride, double riderRating, double driverRating) {
            ratingService.rateDriver(ride, driverRating);
            ratingService.rateRider(ride, riderRating);
        }
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        // Create drivers
        List<Driver> drivers = List.of(
            new Driver("D001", "John",  new Vehicle("ABC-123", "Toyota Camry",  VehicleType.STANDARD),
                       new Location(40.7580, -73.9855, "Times Square")),
            new Driver("D002", "Sarah", new Vehicle("XYZ-456", "BMW 5 Series",  VehicleType.PREMIUM),
                       new Location(40.7489, -73.9680, "Grand Central")),
            new Driver("D003", "Mike",  new Vehicle("DEF-789", "Ford Explorer",  VehicleType.XL),
                       new Location(40.7614, -73.9776, "Rockefeller Center"))
        );

        RideService service = new RideService(
            drivers, new NearestDriverMatcher(), new StandardFareCalculator());

        Rider alice = new Rider("R001", "Alice",
            new Location(40.7550, -73.9790, "5th Ave & 50th St"));

        Location destination = new Location(40.7282, -74.0776, "Hoboken Terminal");

        // Standard ride
        Ride ride1 = service.requestRide(alice, destination, VehicleType.STANDARD);
        ride1.start();
        ride1.complete();
        service.rateAfterRide(ride1, 4.8, 4.9);

        System.out.println("\n--- Surge Pricing Activated ---");
        service.activateSurge(2.5);

        Rider bob = new Rider("R002", "Bob",
            new Location(40.7580, -73.9855, "Times Square"));
        Ride ride2 = service.requestRide(bob, destination, VehicleType.PREMIUM);
        ride2.start();
        ride2.complete();

        System.out.println("\n--- Driver Ratings ---");
        drivers.forEach(d -> System.out.println(d));
    }
}
```

---

## 14. LLD Problem: LRU Cache

### 📖 Requirements

- Fixed capacity cache
- `get(key)` → returns value or -1
- `put(key, value)` → inserts; if at capacity, evicts least recently used
- Both operations must be O(1)
- Thread-safe for concurrent access

### 🔍 Design

```
LRU = Least Recently Used
Combination of:
  HashMap    → O(1) key lookup
  Doubly-Linked List → O(1) insert/delete at head/tail (most/least recently used)

Node: key, value, prev, next
HashMap<K, Node<K,V>>  → instant access
DLL: head = most recent, tail = least recent

On get(k):  find node via map, move to head
On put(k):  if exists → update + move to head
            if new    → add to head; if over capacity → remove tail from DLL + map

Patterns:
  Template Method → LRUCache extends AbstractCache
  Decorator       → ThreadSafeCache wraps LRUCache with locks
```

### 💻 Complete Working Code

```java
import java.util.*;
import java.util.concurrent.locks.*;

public class LRUCacheSystem {

    // ── Node (Doubly Linked List Node) ────────────────────────────────────────

    static class Node<K, V> {
        K    key;
        V    value;
        Node<K,V> prev, next;

        Node(K key, V value) { this.key = key; this.value = value; }
    }

    // ── LRU Cache (Core) ──────────────────────────────────────────────────────

    static class LRUCache<K, V> {
        private final int              capacity;
        private final Map<K, Node<K,V>> map;
        private final Node<K,V>        head;  // dummy head (most recent)
        private final Node<K,V>        tail;  // dummy tail (least recent)
        private       int              size = 0;

        // Stats
        private long hits   = 0;
        private long misses = 0;

        LRUCache(int capacity) {
            this.capacity = capacity;
            this.map      = new HashMap<>(capacity);
            head = new Node<>(null, null);
            tail = new Node<>(null, null);
            head.next = tail;
            tail.prev = head;
        }

        V get(K key) {
            Node<K,V> node = map.get(key);
            if (node == null) { misses++; return null; }
            hits++;
            moveToHead(node);
            return node.value;
        }

        void put(K key, V value) {
            Node<K,V> node = map.get(key);
            if (node != null) {
                node.value = value;
                moveToHead(node);
            } else {
                Node<K,V> newNode = new Node<>(key, value);
                map.put(key, newNode);
                addToHead(newNode);
                size++;
                if (size > capacity) {
                    Node<K,V> evicted = removeTail();
                    map.remove(evicted.key);
                    size--;
                    System.out.printf("[EVICT] key=%s%n", evicted.key);
                }
            }
        }

        boolean containsKey(K key) { return map.containsKey(key); }
        int     size()             { return size;                  }
        int     capacity()         { return capacity;              }
        double  hitRate()          { return hits + misses == 0 ? 0 : (double) hits / (hits + misses); }

        private void addToHead(Node<K,V> node) {
            node.prev = head;
            node.next = head.next;
            head.next.prev = node;
            head.next = node;
        }

        private void removeNode(Node<K,V> node) {
            node.prev.next = node.next;
            node.next.prev = node.prev;
        }

        private void moveToHead(Node<K,V> node) {
            removeNode(node);
            addToHead(node);
        }

        private Node<K,V> removeTail() {
            Node<K,V> real = tail.prev;
            removeNode(real);
            return real;
        }

        void printCache() {
            System.out.print("Cache [head→tail]: ");
            Node<K,V> curr = head.next;
            List<String> items = new ArrayList<>();
            while (curr != tail) {
                items.add(curr.key + "=" + curr.value);
                curr = curr.next;
            }
            System.out.println(items + String.format(" (size=%d/%d, hit=%.0f%%)", size, capacity, hitRate()*100));
        }
    }

    // ── Thread-Safe LRU Cache (Decorator) ─────────────────────────────────────

    static class ThreadSafeLRUCache<K, V> {
        private final LRUCache<K,V>   delegate;
        private final ReadWriteLock   lock = new ReentrantReadWriteLock();

        ThreadSafeLRUCache(int capacity) { this.delegate = new LRUCache<>(capacity); }

        V get(K key) {
            lock.writeLock().lock();  // write lock even for get (modifies order)
            try { return delegate.get(key); }
            finally { lock.writeLock().unlock(); }
        }

        void put(K key, V value) {
            lock.writeLock().lock();
            try { delegate.put(key, value); }
            finally { lock.writeLock().unlock(); }
        }

        void printCache() {
            lock.readLock().lock();
            try { delegate.printCache(); }
            finally { lock.readLock().unlock(); }
        }
    }

    // ── Generic Cache Interface (for extension) ────────────────────────────────

    interface Cache<K, V> {
        V    get(K key);
        void put(K key, V value);
        boolean containsKey(K key);
        int  size();
    }

    // ── Demo ──────────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        System.out.println("=== LRU Cache Demo (capacity=3) ===");
        LRUCache<Integer, String> cache = new LRUCache<>(3);

        cache.put(1, "one");   cache.printCache();
        cache.put(2, "two");   cache.printCache();
        cache.put(3, "three"); cache.printCache();

        cache.get(1);          // access 1 → moves to head
        cache.printCache();

        cache.put(4, "four");  // evicts 2 (LRU)
        cache.printCache();

        cache.put(5, "five");  // evicts 3 (now LRU after 1 was accessed)
        cache.printCache();

        System.out.println("\nget(1): " + cache.get(1));  // hit
        System.out.println("get(2): " + cache.get(2));   // miss (evicted)
        System.out.printf("Hit rate: %.0f%%%n", cache.hitRate() * 100);

        // LeetCode-style test
        System.out.println("\n=== LeetCode LRU Test ===");
        LRUCache<Integer, Integer> lc = new LRUCache<>(2);
        lc.put(1, 1);
        lc.put(2, 2);
        System.out.println(lc.get(1));   // 1
        lc.put(3, 3);                    // evicts key 2
        System.out.println(lc.get(2));   // null (evicted)
        lc.put(4, 4);                    // evicts key 1
        System.out.println(lc.get(1));   // null (evicted)
        System.out.println(lc.get(3));   // 3
        System.out.println(lc.get(4));   // 4
    }
}
```

---

## 15. LLD Problem: Snake and Ladder

### 💻 Complete Working Code

```java
import java.util.*;

public class SnakeAndLadder {

    // ── Board Elements ────────────────────────────────────────────────────────

    record Jump(int from, int to) {
        boolean isSnake()  { return to < from; }
        boolean isLadder() { return to > from; }
    }

    // ── Board ─────────────────────────────────────────────────────────────────

    static class Board {
        private final int size;
        private final Map<Integer, Jump> jumps = new HashMap<>();

        Board(int size) { this.size = size; }

        void addSnake(int head, int tail) {
            if (head <= tail) throw new IllegalArgumentException("Snake head must be > tail");
            jumps.put(head, new Jump(head, tail));
        }

        void addLadder(int bottom, int top) {
            if (bottom >= top) throw new IllegalArgumentException("Ladder bottom must be < top");
            jumps.put(bottom, new Jump(bottom, top));
        }

        int applyJump(int position) {
            if (jumps.containsKey(position)) {
                Jump j = jumps.get(position);
                System.out.printf("    → Hit %s at %d! Goes to %d%n",
                    j.isSnake() ? "SNAKE" : "LADDER", position, j.to());
                return j.to();
            }
            return position;
        }

        int size() { return size; }
    }

    // ── Player ────────────────────────────────────────────────────────────────

    static class Player {
        private final String name;
        private       int    position = 0;  // 0 = before start

        Player(String name) { this.name = name; }

        String name()        { return name;     }
        int    position()    { return position; }
        void   moveTo(int p) { this.position = p; }
        boolean hasWon(int boardSize) { return position >= boardSize; }
    }

    // ── Dice ──────────────────────────────────────────────────────────────────

    static class Dice {
        private final int sides;
        private final Random random;

        Dice(int sides) { this.sides = sides; this.random = new Random(); }
        int roll()      { return random.nextInt(sides) + 1; }
    }

    // ── Game ──────────────────────────────────────────────────────────────────

    static class Game {
        private final Board        board;
        private final Dice         dice;
        private final List<Player> players;
        private       int          currentPlayerIdx = 0;
        private       boolean      gameOver         = false;

        Game(Board board, Dice dice, List<Player> players) {
            this.board   = board;
            this.dice    = dice;
            this.players = players;
        }

        boolean takeTurn() {
            if (gameOver) return false;

            Player current = players.get(currentPlayerIdx);
            int roll = dice.roll();
            int newPos = current.position() + roll;

            System.out.printf("[%s] rolled %d | %d → %d",
                current.name(), roll, current.position(), newPos);

            if (newPos > board.size()) {
                System.out.printf(" (exceeds %d, stays at %d)%n", board.size(), current.position());
            } else {
                System.out.println();
                newPos = board.applyJump(newPos);
                current.moveTo(newPos);

                if (current.hasWon(board.size())) {
                    System.out.printf("🏆 %s WINS at position %d!%n", current.name(), current.position());
                    gameOver = true;
                    return true;
                }
            }

            currentPlayerIdx = (currentPlayerIdx + 1) % players.size();
            return !gameOver;
        }

        void play() {
            System.out.println("=== Snake and Ladder Game START ===");
            int maxTurns = 1000;
            int turn = 0;
            while (!gameOver && turn++ < maxTurns) takeTurn();
            if (!gameOver) System.out.println("Game ended (max turns reached)");
        }
    }

    public static void main(String[] args) {
        Board board = new Board(100);
        board.addSnake(17, 7);   board.addSnake(54, 34);
        board.addSnake(62, 19);  board.addSnake(64, 60);
        board.addSnake(87, 24);  board.addSnake(93, 73);
        board.addSnake(95, 75);  board.addSnake(99, 78);
        board.addLadder(4, 14);  board.addLadder(9, 31);
        board.addLadder(20, 38); board.addLadder(28, 84);
        board.addLadder(40, 59); board.addLadder(51, 67);
        board.addLadder(63, 81); board.addLadder(71, 91);

        List<Player> players = List.of(new Player("Alice"), new Player("Bob"), new Player("Carol"));
        new Game(board, new Dice(6), players).play();
    }
}
```

---

## 16. Common LLD Mistakes

| Mistake | Consequence | Fix |
|---------|-------------|-----|
| **God class** — one class handles everything | Unmaintainable, untestable | Apply SRP: split by responsibility |
| **Anemic model** — data classes with no behavior | Business logic scattered in services | Move behavior to the owning class |
| **Missing interfaces** — concrete dependencies | Cannot swap implementations or mock in tests | Depend on interfaces, inject implementations |
| **No Value Objects** — `String` for email/money | Invalid state representable, no domain validation | `record Email(String value)`, `record Money(...)` |
| **Premature optimization** — complex concurrency for single-thread problem | Over-engineering, bugs | Add thread-safety only when needed |
| **Over-inheritance** — 6-level hierarchy | Fragile base class, impossible to understand | Prefer composition, keep hierarchy ≤ 2 deep |
| **Missing state machine** — status as raw string | Invalid transitions allowed | Enum + sealed interfaces + pattern matching |
| **Public mutable fields** | Any caller can corrupt state | `private final` + controlled mutation methods |
| **Long constructor parameters** | Hard to call, easy to mix up args | Builder pattern |
| **Singleton for everything** | Hidden global state, untestable | Singleton only for truly singular resources (one DB pool) |
| **Ignoring thread safety in shared objects** | Race conditions | `synchronized`, `AtomicXxx`, or ConcurrentHashMap |
| **Not using enums for fixed sets** | Invalid values possible at runtime | Enum for status, type, category |

---

## 17. Best Practices

### 🎯 Class Design

1. **One class, one responsibility** — if you describe a class using "and", split it.
2. **Small, focused interfaces** — prefer 3-method interfaces over 15-method ones.
3. **Immutable by default** — `private final` fields, no setters unless you have a reason.
4. **Value Objects for domain concepts** — `Money`, `Email`, `ISBN`, `DateRange` as records.
5. **Enums for closed sets** — `OrderStatus`, `VehicleType`, `RoomType`.

### 🎯 Relationships

6. **Favor composition over inheritance** — use HAS-A unless IS-A is genuinely correct.
7. **Depend on abstractions** — method parameters should be interface types.
8. **Avoid bidirectional dependencies** — if A knows about B and B knows about A, add a mediator.
9. **Cardinalities matter** — a `Booking` HAS exactly ONE `Room`; a `Room` HAS zero-or-many `Booking`.

### 🎯 Patterns

10. **State machine for lifecycle** — Order, Booking, Ride, ATM always have a lifecycle.
11. **Strategy for interchangeable algorithms** — FeeCalculator, SortStrategy, MatchingAlgorithm.
12. **Observer for event notification** — decouple sender from receivers.
13. **Builder for complex object construction** — 4+ constructor params → Builder.
14. **Singleton sparingly** — only for resources where exactly one makes conceptual sense.

### 🎯 Interview Tips

15. **Clarify before designing** — always ask 3-5 questions before drawing a single class.
16. **Start with the domain model** — identify entities and relationships first.
17. **Speak while designing** — interviewers want to hear your thought process.
18. **Handle concurrency explicitly** — mention which classes need thread safety and why.
19. **Drive to code** — design is only half the interview; write the working Java skeleton.
20. **Handle edge cases** — what happens when the parking lot is full? When a booking conflicts?

---

## 18. Interview Q&A — LLD

**Q: What is the difference between LLD and HLD?**  
A: HLD defines the system's architectural components — services, databases, message queues, and their interactions. LLD defines the class structure within one component — classes, methods, design patterns, and interactions at code level. HLD is about "what systems" and how they communicate; LLD is about "how one system is built" internally.

**Q: How do you identify classes from requirements?**  
A: Use noun extraction — nouns in requirements are candidate classes. Filter: does this noun have its own data AND behavior? Is it tracked over time (entity) or defined by its values (value object)? Group related nouns that change together into the same class. Verbs become methods; adjectives become enums or states.

**Q: How would you design a thread-safe LRU cache?**  
A: Core structure: `HashMap<K, Node>` for O(1) lookup + doubly linked list for O(1) promotion and eviction. Wrap with `ReentrantReadWriteLock` — write lock for both `get` (modifies order) and `put`. For higher concurrency, partition into segments (like Java 7 `ConcurrentHashMap`) or use `LinkedHashMap` with `accessOrder=true` inside a synchronized method.

**Q: Which design pattern would you use for a vending machine?**  
A: State pattern — the vending machine has explicit states: `Idle`, `HasMoney`, `SelectionMade`, `Dispensing`, `ChangeDue`. Each state handles events (insertCoin, selectItem, cancel) differently. Transitions are explicit and validated. This prevents invalid operations (can't dispense without selection, can't select without money).

**Q: How do you prevent double-booking in a hotel or cinema system?**  
A: Use optimistic locking (database `version` column) or pessimistic locking. In memory: use `synchronized` blocks or `ReentrantLock` on the resource (seat/room). The atomic pattern: `hold()` → payment → `confirm()`. If payment fails, `release()` the hold. Holds expire automatically (TTL) to prevent abandoned reservations. In production: database transactions with `SELECT FOR UPDATE` and isolation level `SERIALIZABLE` or `REPEATABLE_READ`.

**Q: Why prefer Strategy over if-else/switch for algorithms?**  
A: Strategy makes the algorithm an object — it can be injected, tested independently, changed at runtime, and extended without modifying existing code (OCP). An if-else chain requires modifying the class to add a new algorithm — every change risks breaking existing logic. Strategy also makes the algorithm explicit in the type system; the compiler catches missing cases if using sealed types.

**Q: What is the Facade pattern and when would you use it?**  
A: Facade provides a simplified interface to a complex subsystem. Use it when: a subsystem has many interdependent classes, clients need only a subset of the subsystem's capability, or you want to layer the architecture (client → Facade → subsystem). Example: `OrderFacade.placeOrder()` hides the orchestration of validation, inventory reservation, payment, shipping, and notification.

**Q: How do you handle the "no available spots" case in the Parking Lot?**  
A: Return an `Optional<Ticket>` from `parkVehicle()` instead of throwing an exception — full lot is a normal business condition, not an exceptional one. Alternatively, throw a specific checked or unchecked exception (`NoSpotAvailableException`) with clear semantics, and let the caller decide how to handle it (show user a message, wait, try another lot). Never return `null`.

**Q: How would you add surge pricing to the Ride Sharing system without changing existing code?**  
A: Decorator pattern on `FareCalculator`. Create `SurgeFareCalculator(FareCalculator base, double multiplier)` that wraps the existing calculator and multiplies the result. Inject it dynamically when surge conditions are detected. No existing code changes — pure extension (Open/Closed Principle).

**Q: What is the Command pattern and how does it enable undo?**  
A: Command encapsulates an operation as an object with `execute()` and `undo()` methods. A history stack stores executed commands. Undo pops the stack and calls `undo()` on the top command. Each command captures enough state to reverse itself (e.g., `InsertTextCommand` stores the inserted text and position; `undo()` deletes it). This decouples the requester (UI button) from the executor (editor model).
