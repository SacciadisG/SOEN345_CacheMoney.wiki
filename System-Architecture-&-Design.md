# System Architecture 
SpareSeat is a two-tier client-server system in which a native Android mobile application communicates over REST/JSON with a Spring Boot backend API. The backend is the single source of truth for all domain data (i.e. users, events, and reservations) persisted in a relational database via JPA, while the Android client is a thin presentation layer responsible for rendering UI, capturing input, managing local session state, and making asynchronous HTTP calls. There is no intermediate gateway; the client speaks directly to the backend's REST endpoints. Notification is handled server-side: after a reservation is created, the backend dispatches an email confirmation through Spring's JavaMailSender, meaning the client is decoupled from the notification mechanism entirely. 


The backend is structured as a classic Spring Boot layered architecture. The outermost layer is a set of REST controllers (UserController, EventController, ReservationController) mapped under /api/, which accept request DTOs, delegate to the service layer, and return response DTOs. Hence, entities are never exposed directly. The service layer (UserService, EventService, ReservationService) encapsulates all business rules: input validation, duplicate checking, password hashing via BCryptPasswordEncoder, entity assembly, and email dispatch via the EmailService interface (implemented by GmailEmailService). The repository layer consists of Spring Data JPA interfaces (UserRepository, EventRepository, ReservationRepository) that abstract persistence into declarative query methods. Cross-cutting error handling is centralized in a GlobalExceptionHandler (@RestControllerAdvice) that translates exceptions into uniform JSON error responses. The three domain entities — User, Event, and Reservation — are mapped to relational tables, with Event holding a many-to-one foreign key to User (the organizer) and Reservation acting as a join entity with many-to-one relationships to both User and Event. 

The Android client is a conventional activity-based Android application. It uses Retrofit 2 with Gson serialization to call the backend, configured in ApiClient to point at the emulator's localhost alias in debug builds. The ApiService interface mirrors the backend's REST contract: login, register, list all events, list events by organizer, and create/update/delete events. Session persistence is handled locally through SessionManager, wihich stores the logged-in user's ID, name, email, phone, and role. On launch, WelcomeActivity checks session state and routes to either LoggedInActivity (customer view with event browsing, search, and filtering via EventAdapter) or HostDashboardActivity (host view with CRUD operations via HostEventAdapter and a dialog-based event form). Authentication screens (SignInActivity, SignUpActivity) support both email and phone number input modes and perform client-side validation before dispatching API calls. 

**Architecture Diagram**
![345_Arch_Diagram](https://github.com/user-attachments/assets/a9c209f8-2b35-4d87-8ed6-b178a049a046)


# System Design
## Database Design <br>
The SpareSeat relational schema maps each core domain concept ****(Users, Events, and Reservations)**** to its own table, directly reflecting the entities identified during requirements analysis. 

The ****Users**** table is the central identity store. It holds a BCrypt-hashed password, contact fields (email and phone_number, both unique-constrained to enforce one account per credential), and a role column that lets the service layer distinguish customers from hosts without a separate table or join. 

The ****Events**** table captures all bookable-event metadata (i.e. title, date, location, category, capacity, description, and status). Rather than embedding organizer information, it references users through a many-to-one foreign key (organizer_id), so a single host can manage many events without data duplication and profile changes propagate automatically. 

The ****Reservations**** table is an associative entity linking customers to events via foreign keys to both users.id and events.event_id, modelling the many-to-many booking relationship. It carries a quantity attribute to record tickets per reservation. Isolating bookings in their own table keeps capacity accounting to a simple aggregation query and provides a stable primary key for confirmation emails and cancellation flows. 

All primary keys use auto-incrementing identity generation. Not-null constraints on critical columns (password hash, event title/date/location/capacity, reservation quantity and both reservation foreign keys, ) enforce data integrity at the persistence layer, serving as a defence-in-depth complement to the service-layer validation described in the non-functional requirements. The accompanying database design schema & related class diagram can be found below. 

**Database Design Schema**
<img alt="345_Database_Design" src="https://github.com/user-attachments/assets/46813d60-80d7-4b6e-bc4e-308da46d0073" />


## Class Diagram
// PLACEHOLDER <br>
**UML Class Diagram**
![345_Class_Diagram](https://github.com/user-attachments/assets/ba406e62-5df5-4b45-9f07-c01229f569d7)

## Sequence Diagrams
**User Login** <br>
A client submits an email or phone number along with a password. The system looks up the matching user, verifies the password hash, and returns the authenticated user profile.
<img alt="SD_UserLogin" src="https://github.com/user-attachments/assets/2e8e8d97-7b0b-43c1-89df-d40e1737abad" />

**User Registration** <br>
A client submits a registration request with name, credentials (email or phone), password, and role. The system checks for duplicate accounts, hashes the password via BCrypt, persists the new user, and returns the user profile.
<img alt="SD_UserRegistration" src="https://github.com/user-attachments/assets/258db2bd-9170-4f46-b4c7-d4b2b0309013" />

**Browse All Events** <br>
A client requests the full list of available events. The system retrieves all events from the database and returns them as a list of event response DTOs.
<img alt="SD_BrowseEvents" src="https://github.com/user-attachments/assets/139a845f-b507-4eec-8d2a-78dc47efff39" />

**Host Adds Event** <br>
A host submits a new event with title, date, location, category, and capacity. The system verifies the organizer exists, validates the event fields, saves the event, and returns the created event.
<img alt="SD_AddEvent" src="https://github.com/user-attachments/assets/48e856c7-e9ee-4af3-8919-e24e675db21b" />

**Host Updates Event** <br>
A host submits updated details for an existing event. The system fetches the original event by ID, validates and merges the changes, saves the updated entity, and returns it.
<img alt="SD_EditEvent" src="https://github.com/user-attachments/assets/246f2d98-fb03-4b62-ae8f-1402f8cf8fc4" />

**Host Deletes Event** <br>
A host requests deletion of an event by ID. The system confirms the event exists, removes it from the database, and returns a 204 No Content response.
<img alt="SD_DeleteEvent" src="https://github.com/user-attachments/assets/cf2fe195-49e5-4342-a5d4-89ecddf85adb" />

**User Creates Reservation to an Event** <br>
A customer submits a reservation request specifying a user, event, and ticket quantity. The system fetches both entities, persists the reservation, sends an email confirmation via SMTP, and returns a reservation summary.
<img alt="SD_CreateRes" src="https://github.com/user-attachments/assets/9a074b56-3ce1-418b-8f50-cc0570fbbb17" />
