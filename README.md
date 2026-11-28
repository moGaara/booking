# Flight & Hotel Booking System

A web-based flight and hotel booking platform that allows users to search, compare, book, retrieve, and manage their travel reservations.

The system uses **[Duffel](https://duffel.com/)** to integrate with flight content and booking services. Hotel services are designed to integrate with a separate hotel provider.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Main Features](#main-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Flight Booking Workflow](#flight-booking-workflow)
- [Flight Booking Sequence Diagram](#flight-booking-sequence-diagram)
- [Booking Retrieval Workflow](#booking-retrieval-workflow)
- [Booking Retrieval Sequence Diagram](#booking-retrieval-sequence-diagram)
- [Flight Cancellation Workflow](#flight-cancellation-workflow)
- [Flight Cancellation Sequence Diagram](#flight-cancellation-sequence-diagram)
- [Database Design](#database-design)
- [Project Structure](#project-structure)
- [External Integrations](#external-integrations)

---

## Project Overview

The Flight & Hotel Booking System provides users with a centralized platform to manage their travel arrangements.

Users can:

- Search for available flights and hotels.
- View flight and hotel details.
- Select and book flights.
- Make hotel reservations.
- View their booking history.
- Retrieve detailed booking information.
- Cancel eligible flight reservations.
- Track booking, cancellation, and payment statuses.

### Flight Integration

The system integrates with **Duffel API** to handle flight-related operations, including:

- Searching for flights and available offers.
- Retrieving offer details.
- Creating flight orders.
- Retrieving order details.
- Requesting cancellation quotes.
- Confirming eligible cancellations.

### Hotel Integration

Hotel functionality is designed to communicate with a separate hotel booking provider.

The hotel integration should be isolated behind its own service layer so that the provider can be changed without affecting the main booking business logic.

---

## Main Features

### 1. Flight Booking

- Search available flights.
- Retrieve flight offers from Duffel.
- Display flight details and prices.
- Collect passenger information.
- Create flight orders through Duffel.
- Save booking information in the local database.

### 2. Hotel Booking

- Search available hotels.
- Display hotel details, rooms, and prices.
- Collect guest information.
- Create hotel reservations through the hotel provider.
- Store reservation information locally.

### 3. Booking Management

- View all user bookings.
- Retrieve detailed flight and hotel booking information.
- Track booking statuses.
- View passenger and guest information.

### 4. Cancellation Management

- Check whether a flight order supports cancellation.
- Request cancellation quotes.
- Display available refund information.
- Allow users to confirm or reject cancellation.
- Track cancellation and customer refund statuses.

---

## Technology Stack

Update this section to match the technologies actually used in the project.

| Component | Technology |
|---|---|
| Backend | Java |
| Framework | Spring Boot |
| Flight API | Duffel |
| Hotel API | Hotel provider integration (TBD) |
| Database | PostgreSQL |
| API Communication | REST APIs |
| API Documentation | Swagger / OpenAPI |
| Containerization | Docker |

---

## System Architecture

The application follows a layered architecture.

```mermaid
flowchart TD
    A[User] --> B[Frontend]
    B --> C[Backend REST API]

    C --> D[Authentication]
    C --> E[Booking Service]
    C --> F[Flight Service]
    C --> G[Hotel Service]
    C --> H[Payment Service]

    E --> I[Booking Repository]
    F --> J[Duffel Service]
    G --> K[Hotel Provider Service]
    H --> L[Payment Gateway]

    I --> M[(Database)]
    J --> N[Duffel API]
    K --> O[Hotel Provider API]
```

### Main Backend Components

| Component | Responsibility |
|---|---|
| BookingController | Exposes booking-related REST endpoints |
| BookingService | Coordinates booking operations |
| FlightService | Handles flight search and flight-related business logic |
| DuffelService | Communicates with Duffel API |
| HotelService | Handles hotel-related business logic |
| PaymentService | Handles customer payments and refunds |
| BookingRepository | Manages booking persistence |
| BookingMapper | Converts entities and external API responses into DTOs |

---

# Flight Booking Workflow

## 1. Booking Flowchart

This diagram describes the process of booking a flight using Duffel.

```mermaid
flowchart TD
    A([User selects flight]) --> B[Retrieve selected offer]
    B --> C{Offer expired?}

    C -- Yes --> D[Ask user to search again]
    C -- No --> E[Collect passenger details]

    E --> F[Validate passengers]
    F --> G{Valid?}
    G -- No --> E
    G -- Yes --> H[Collect additional services]

    H --> I[Calculate accurate final price]
    I --> J[Display booking summary]
    J --> K{User confirms?}

    K -- No --> Z([Checkout cancelled])
    K -- Yes --> L[Collect customer payment]

    L --> M{Payment successful?}
    M -- No --> N[Handle payment failure]
    N --> Z

    M -- Yes --> O[Create Duffel order]
    O --> P{Duffel response}

    P -- 201 --> Q[Save order and booking reference]
    P -- 200 --> R[Booking confirmed, await order details]
    P -- 202 --> S[Await webhook notification]
    P -- Error --> T[Handle error and reconcile outcome]

    R --> U[Retrieve order details]
    S --> V{Webhook event}
    V -- order.created --> U
    V -- order.creation_failed --> T

    U --> Q
    Q --> W[Update booking status]
    W --> X[Send confirmation to customer]
    X --> Y([Booking completed])
```

### Booking Process Explanation

1. **Flight Search:** The user searches for flights by providing origin, destination, departure date, and passenger information.
2. **Retrieve Offers:** The backend communicates with Duffel to retrieve available flight offers.
3. **Flight Selection:** The user selects an offer.
4. **Offer Validation:** The backend retrieves the latest offer details and checks its validity.
5. **Passenger Information:** The user provides the required passenger details.
6. **Booking Summary:** The system displays the flight details, passenger information, and total price.
7. **Confirmation and Payment:** The user confirms the booking. Payment and authorization follow the selected Duffel payment model and the application's payment integration.
8. **Create Order:** The backend sends the required information to Duffel to create the flight order.
9. **Persistence:** The system stores the resulting order ID and booking information in its database.
10. **Confirmation:** The user receives the booking result.

> **Important:** The exact payment and order-creation sequence depends on the Duffel payment model being used. Do not assume that every integration must collect the customer's payment before creating the Duffel order.

## 2. Booking Sequence Diagram

```mermaid

sequenceDiagram
    autonumber
    actor User
    participant FE as Frontend
    participant BS as BookingService
    participant DS as DuffelService
    participant PS as PaymentService
    participant DB as Database
    participant Duffel as Duffel API

    User->>FE: Select flight and submit passengers
    FE->>BS: bookFlight(userId, offerId, passengers)

    BS->>DS: getOffer(offerId)
    DS->>Duffel: GET /air/offers/{offerId}
    Duffel-->>DS: Offer details
    DS-->>BS: Offer

    BS->>BS: Check offer expiration
    BS->>BS: Validate passenger details

    alt Offer expired or invalid
        BS-->>FE: Return validation error
        FE-->>User: Display error
    else Offer and passengers valid
        BS->>DB: Create booking (PENDING)
        DB-->>BS: Booking ID

        BS-->>FE: Display booking summary
        FE-->>User: Request confirmation

        alt User cancels
            User->>FE: Cancel booking
            FE->>BS: Cancel checkout
            BS->>DB: Update status (CANCELLED)
            BS-->>FE: Booking cancelled

        else User confirms
            User->>FE: Confirm booking
            FE->>BS: Confirm booking

            BS->>PS: Process payment
            PS-->>BS: Payment result

            alt Payment failed
                BS->>DB: Update status (PAYMENT_FAILED)
                BS-->>FE: Payment failed
                FE-->>User: Display payment error

            else Payment successful
                BS->>DB: Save payment reference
                BS->>DS: Create order(offer, passengers, payment)
                DS->>Duffel: POST /air/orders
                Duffel-->>DS: Order response

                alt HTTP 201 - Order created
                    DS-->>BS: Order details
                    BS->>DB: Save Duffel order and reference
                    BS->>DB: Update status (CONFIRMED)
                    BS-->>FE: Booking confirmed
                    FE-->>User: Display confirmation

                else HTTP 200 - Await order details
                    DS-->>BS: Successful response
                    BS->>DB: Update status (PROCESSING)
                    BS-->>FE: Booking processing
                    FE-->>User: Display pending confirmation

                else HTTP 202 - Async processing
                    DS-->>BS: Accepted response
                    BS->>DB: Update status (PROCESSING)
                    BS-->>FE: Booking processing
                    FE-->>User: Display pending confirmation

                else Error or uncertain outcome
                    DS-->>BS: Error response
                    BS->>DB: Update status (REQUIRES_RECONCILIATION)
                    BS-->>FE: Booking requires review
                    FE-->>User: Display booking status
                end
            end
        end
    end

```

---

# Booking Retrieval Workflow

Users should be able to view their existing bookings and retrieve the latest available flight or hotel details.

## 1. Booking Retrieval Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[User opens My Bookings]
    B --> C[Frontend requests booking list]
    C --> D[Backend gets authenticated user ID]
    D --> E[Fetch bookings from database]
    E --> F[Display booking list]
    F --> G[User selects a booking]
    G --> H[Request booking details]
    H --> I[Find booking in database]
    I --> J{Booking exists and belongs to user?}

    J -->|No| K[Return 404 Not Found]
    J -->|Yes| L{Booking type?}

    L -->|Flight| M[Get Duffel Order ID]
    M --> N[Retrieve order from Duffel API]

    L -->|Hotel| O[Get hotel reservation ID]
    O --> P[Retrieve reservation from hotel provider]

    N --> Q{External request successful?}
    P --> Q

    Q -->|No| R[Return stored details or an appropriate error]
    Q -->|Yes| S[Combine local and provider data]

    S --> T[Return booking details]
    R --> U([End])
    T --> V[Display booking details]
    V --> U
    K --> U
```

### Retrieval Process Explanation

1. The user opens the **My Bookings** page.
2. The backend retrieves the user's bookings from the local database.
3. The frontend displays a list of bookings.
4. The user selects a specific booking.
5. The backend retrieves the booking and verifies ownership.
6. The backend checks the booking type:
   - For flights, it uses the stored Duffel order ID.
   - For hotels, it uses the hotel provider's reservation ID.
7. The backend retrieves the latest information from the corresponding provider.
8. The backend combines the provider response with locally stored information.
9. The frontend displays the booking details.

## 2. Booking Retrieval Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BS as BookingService
    participant DB as Database
    participant DS as DuffelService
    participant Duffel as Duffel API
    participant HS as HotelService
    participant Hotel as Hotel Provider API

    User->>FE: Open My Bookings
    FE->>BS: GET /api/bookings
    BS->>DB: Find bookings by user ID
    DB-->>BS: Booking list
    BS-->>FE: Return booking summaries
    FE-->>User: Display bookings

    User->>FE: Select booking
    FE->>BS: GET /api/bookings/{bookingId}
    BS->>DB: Find booking by ID
    DB-->>BS: Booking information

    BS->>BS: Verify booking ownership

    alt Booking not found or unauthorized
        BS-->>FE: Return not found response
        FE-->>User: Display error
    else Flight booking
        BS->>DS: Retrieve order
        DS->>Duffel: GET /air/orders/{orderId}
        Duffel-->>DS: Flight order details
        DS-->>BS: Order details
        BS->>BS: Combine local and Duffel data
        BS-->>FE: Booking details
        FE-->>User: Display flight details
    else Hotel booking
        BS->>HS: Retrieve reservation
        HS->>Hotel: Retrieve reservation
        Hotel-->>HS: Hotel reservation details
        HS-->>BS: Reservation details
        BS->>BS: Combine local and provider data
        BS-->>FE: Booking details
        FE-->>User: Display hotel details
    end
```

### Recommended Booking Details

| Information | Source |
|---|---|
| Internal booking ID | Local database |
| Provider order / reservation ID | Local database |
| Booking status | Local database, synchronized with provider |
| Flight itinerary | Duffel |
| Passenger details | Duffel / local database |
| Baggage information | Duffel |
| Hotel and room details | Hotel provider |
| Customer payment status | Local database |
| Cancellation status | Local database and provider |

> **Design consideration:** Avoid calling external providers for every booking in the booking-list endpoint. Retrieve the list from your database, then fetch the latest provider information when the user opens an individual booking. Store enough booking information locally to display essential details if a provider is temporarily unavailable.

---

# Flight Cancellation Workflow

Cancellation is a separate process from booking. A successful cancellation with the airline does not necessarily mean that the customer has already received their money back.

Duffel supports cancellation workflows for eligible orders. The backend should check the order's available actions before attempting cancellation.

## 1. Cancellation Flowchart

```mermaid

flowchart TD
    A([User requests cancellation]) --> B[Receive booking ID]
    B --> C[Retrieve booking from database]
    C --> D{Booking belongs to user?}

    D -- No --> E[Return unauthorized or not found]
    D -- Yes --> F{Booking already cancelled?}

    F -- Yes --> G[Return already cancelled]
    F -- No --> H[Get order from Duffel]

    H --> I[Check available_actions]
    I --> J{Cancel action available?}

    J -- No --> K[Inform user manual cancellation required]
    J -- Yes --> L[Request cancellation quote]

    L --> M[POST /air/order_cancellations]
    M --> N{Quote successfully created?}

    N -- No --> O[Handle Duffel error]
    N -- Yes --> P[Extract refund details]

    P --> Q[Display refund amount and method]
    Q --> R{User confirms cancellation?}

    R -- No --> S([Keep booking active])
    R -- Yes --> T{Quote expired?}

    T -- Yes --> L
    T -- No --> U[Confirm cancellation with Duffel]

    U --> V[POST /air/order_cancellations/id/actions/confirm]
    V --> W{Cancellation confirmed?}

    W -- No --> X[Handle error and reconcile order]
    W -- Yes --> Y[Save cancellation details]

    Y --> Z[Update booking status to CANCELLED]
    Z --> AA{Customer refund required?}

    AA -- Yes --> AB[Refund customer through payment gateway]
    AB --> AC{Customer refund successful?}
    AC -- No --> AD[Mark refund as PENDING]
    AC -- Yes --> AE[Mark refund as COMPLETED]

    AA -- No --> AE
    AD --> AF([Notify customer and support])
    AE --> AF

```

### Cancellation Process Explanation

1. The user requests cancellation.
2. The backend retrieves the booking from the database.
3. The backend verifies that the booking belongs to the authenticated user.
4. The backend retrieves the corresponding Duffel order.
5. The backend checks whether cancellation is supported through the order's available actions.
6. If cancellation is supported, the backend requests a cancellation quote.
7. The system displays the cancellation and refund information to the user.
8. The user confirms or rejects the cancellation.
9. If confirmed, the backend checks that the quote is still valid.
10. The backend confirms the cancellation with Duffel.
11. The backend updates the local cancellation and booking records.
12. If a customer refund is required, the payment service handles it separately.
13. The user receives the cancellation result.

> **Important:** A cancellation quote is not the same as a confirmed cancellation. The user must explicitly confirm the cancellation, and the backend must handle quote expiration and uncertain API outcomes.

## 2. Cancellation Sequence Diagram

```mermaid

sequenceDiagram
    autonumber
    actor User
    participant FE as Frontend
    participant BS as BookingService
    participant DS as DuffelService
    participant PS as PaymentService
    participant DB as Database
    participant Duffel as Duffel API

    User->>FE: Request booking cancellation
    FE->>BS: cancelBooking(userId, bookingId)

    BS->>DB: Find booking
    DB-->>BS: Booking details

    BS->>BS: Verify ownership and booking status

    alt Booking not found or unauthorized
        BS-->>FE: Booking not found
        FE-->>User: Display error

    else Already cancelled
        BS-->>FE: Already cancelled
        FE-->>User: Display message

    else Booking can be cancelled
        BS->>DS: getOrder(duffelOrderId)
        DS->>Duffel: GET /air/orders/{id}
        Duffel-->>DS: Order details
        DS-->>BS: Order details

        BS->>BS: Check available_actions

        alt Cancel action unavailable
            BS-->>FE: Manual cancellation required
            FE-->>User: Display instructions

        else Cancellation available
            BS->>DS: createCancellationQuote(orderId)
            DS->>Duffel: POST /air/order_cancellations
            Duffel-->>DS: Cancellation quote
            DS-->>BS: Quote details

            BS->>DB: Save cancellation quote
            BS-->>FE: Return refund details
            FE-->>User: Display refund amount and method

            alt User rejects cancellation
                User->>FE: Reject cancellation
                FE->>BS: Reject quote
                BS->>DB: Update cancellation status (REJECTED)
                BS-->>FE: Keep booking active

            else User confirms cancellation
                User->>FE: Confirm cancellation
                FE->>BS: confirmCancellation(quoteId)

                BS->>BS: Check quote expiration

                alt Quote expired
                    BS-->>FE: Quote expired
                    FE-->>User: Request new quote

                else Quote valid
                    BS->>DS: confirmCancellation(quoteId)
                    DS->>Duffel: POST /air/order_cancellations/{id}/actions/confirm
                    Duffel-->>DS: Cancellation response
                    DS-->>BS: Cancellation result

                    alt Cancellation failed or uncertain
                        BS->>DB: Update status (REQUIRES_REVIEW)
                        BS-->>FE: Cancellation under review
                        FE-->>User: Display pending status

                    else Cancellation confirmed
                        BS->>DB: Save cancellation details
                        BS->>DB: Update booking status (CANCELLED)

                        opt Customer refund required
                            BS->>PS: refundCustomer(amount)
                            PS-->>BS: Refund result

                            alt Refund successful
                                BS->>DB: Update refund status (COMPLETED)
                            else Refund failed
                                BS->>DB: Update refund status (PENDING)
                            end
                        end

                        BS->>BS: Notify customer
                        BS-->>FE: Cancellation result
                        FE-->>User: Display cancellation confirmation
                    end
                end
            end
        end
    end

```

### Important Cancellation Design Decisions

- **Booking cancellation and payment refund are separate lifecycles.** A booking can be cancelled while the customer's refund is still pending.
- Never assume that the airline's refund is automatically transferred to the customer through your payment gateway.
- Handle non-refundable fares and airline credits.
- Validate quote expiration before confirmation.
- Avoid blindly retrying a cancellation request after a timeout. First reconcile the order and cancellation status with Duffel.

---

# Database Design

The database stores the application's users, bookings, payments, and cancellation records.

## 1. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USER ||--o{ BOOKING : owns
    BOOKING ||--o{ PAYMENT : has
    BOOKING ||--o{ CANCELLATION : has

    USER {
        bigint id PK
        string email
        string full_name
        datetime created_at
    }

    BOOKING {
        bigint id PK
        bigint user_id FK
        string booking_type
        string provider
        string provider_reference
        string duffel_order_id
        decimal total_amount
        string currency
        string status
        datetime created_at
    }

    PAYMENT {
        bigint id PK
        bigint booking_id FK
        string transaction_reference
        decimal amount
        string currency
        string payment_status
        string refund_status
        decimal refunded_amount
        datetime created_at
        datetime refunded_at
    }

    CANCELLATION {
        bigint id PK
        bigint booking_id FK
        string provider_cancellation_id
        decimal refund_amount
        string refund_currency
        string refund_to
        datetime expires_at
        datetime confirmed_at
        string status
        datetime created_at
    }
```

## 2. Entity Explanations

### USER

Stores registered users.

- `id`: Unique user identifier.
- `email`: User email address.
- `full_name`: User's full name.

### BOOKING

Stores flight and hotel booking information.

- `id`: Internal booking identifier.
- `user_id`: Reference to the booking owner.
- `booking_type`: FLIGHT or HOTEL.
- `provider`: External provider used for the reservation.
- `provider_reference`: External provider's booking reference.
- `duffel_order_id`: Duffel order ID for flight bookings.
- `total_amount`: Booking amount.
- `currency`: Booking currency.
- `status`: Current booking status.

### PAYMENT

Stores customer payment and refund information.

- `transaction_reference`: Payment gateway transaction ID.
- `amount`: Original payment amount.
- `payment_status`: Payment lifecycle status.
- `refund_status`: Refund lifecycle status.
- `refunded_amount`: Amount refunded to the customer.

### CANCELLATION

Stores cancellation quotes and cancellation attempts.

- `provider_cancellation_id`: External cancellation identifier.
- `refund_amount`: Expected or quoted refund amount.
- `refund_currency`: Currency of the refund.
- `refund_to`: Refund destination.
- `expires_at`: Cancellation quote expiration time.
- `confirmed_at`: Cancellation confirmation time.
- `status`: Current cancellation status.

---

## 3. Suggested Status Enums

### BookingStatus

```java
public enum BookingStatus {
    PENDING,
    CONFIRMED,
    CANCELLATION_PENDING,
    CANCELLED,
    FAILED
}
```

### CancellationStatus

```java
public enum CancellationStatus {
    QUOTE_PENDING,
    AWAITING_CUSTOMER_CONFIRMATION,
    REJECTED,
    EXPIRED,
    CANCELLATION_PROCESSING,
    CONFIRMED,
    FAILED,
    REQUIRES_REVIEW
}
```

### RefundStatus

```java
public enum RefundStatus {
    NOT_REQUIRED,
    PENDING,
    PROCESSING,
    COMPLETED,
    FAILED
}
```

These statuses should be adapted to the actual provider responses and business rules.

---

# Project Structure

A suggested Spring Boot package structure:

```text
src/main/java/com/example/booking
│
├── config
│
├── controller
│   ├── BookingController.java
│   ├── FlightController.java
│   └── HotelController.java
│
├── service
│   ├── BookingService.java
│   ├── FlightService.java
│   ├── HotelService.java
│   ├── PaymentService.java
│   └── CancellationService.java
│
├── integration
│   ├── duffel
│   │   ├── DuffelService.java
│   │   ├── DuffelClient.java
│   │   └── dto
│   │
│   └── hotel
│       ├── HotelProviderService.java
│       ├── HotelProviderClient.java
│       └── dto
│
├── repository
│   ├── BookingRepository.java
│   ├── PaymentRepository.java
│   └── CancellationRepository.java
│
├── entity
│   ├── User.java
│   ├── Booking.java
│   ├── Payment.java
│   └── Cancellation.java
│
├── dto
│
├── mapper
│
└── exception
```

---

# External Integrations

## Duffel API

Official website: https://duffel.com/

Official documentation: https://duffel.com/docs

The Duffel integration is responsible for flight-related operations.

| Operation | Responsibility |
|---|---|
| Flight Search | Search for available flights |
| Offer Retrieval | Retrieve and validate selected offers |
| Order Creation | Create flight bookings |
| Order Retrieval | Retrieve existing flight orders |
| Cancellation Quote | Request cancellation and refund information |
| Cancellation Confirmation | Confirm eligible cancellations |

## Hotel Provider

The hotel integration is independent of Duffel.

The hotel provider should expose operations such as:

- Hotel search.
- Room and rate retrieval.
- Reservation creation.
- Reservation retrieval.
- Reservation cancellation.

The exact API endpoints and cancellation rules depend on the hotel provider selected.

---

## Design Principles

1. **Separation of Concerns:** Keep controllers, services, repositories, and external API clients independent.
2. **Provider Isolation:** Keep Duffel-specific logic inside the Duffel integration layer.
3. **Data Persistence:** Store booking information locally rather than relying entirely on external APIs.
4. **Ownership Validation:** Users must only access their own bookings.
5. **Payment Separation:** Handle customer payments and refunds independently from provider booking operations.
6. **Error Handling:** Handle external API failures, timeouts, and uncertain transaction outcomes.
7. **Status Management:** Track booking, cancellation, and refund statuses separately.
8. **Security:** Never expose provider API keys or sensitive credentials to the frontend.

---

## Future Improvements

- Add webhook handling for asynchronous booking and order updates.
- Implement retry and reconciliation mechanisms for failed external API requests.
- Add email notifications for booking confirmations and cancellations.
- Add support for multiple flight and hotel providers.
- Implement automated integration and end-to-end tests.
- Add monitoring and logging for external API requests.

---

**Note:** This README describes the intended system design. Update the technology stack, hotel provider, endpoint details, and diagrams as the implementation evolves.
