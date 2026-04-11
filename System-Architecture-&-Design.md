# System Architecture 
SpareSeat is a two-tier client-server system in which a native Android mobile application communicates over REST/JSON with a Spring Boot backend API. The backend is the single source of truth for all domain data (i.e. users, events, and reservations) persisted in a relational database via JPA, while the Android client is a thin presentation layer responsible for rendering UI, capturing input, managing local session state, and making asynchronous HTTP calls. There is no intermediate gateway; the client speaks directly to the backend's REST endpoints. Notification is handled server-side: after a reservation is created, the backend dispatches an email confirmation through Spring's JavaMailSender, meaning the client is decoupled from the notification mechanism entirely. 


The backend is structured as a classic Spring Boot layered architecture. The outermost layer is a set of REST controllers (UserController, EventController, ReservationController) mapped under /api/, which accept request DTOs, delegate to the service layer, and return response DTOs. Hence, entities are never exposed directly. The service layer (UserService, EventService, ReservationService) encapsulates all business rules: input validation, duplicate checking, password hashing via BCryptPasswordEncoder, entity assembly, and email dispatch via the EmailService interface (implemented by GmailEmailService). The repository layer consists of Spring Data JPA interfaces (UserRepository, EventRepository, ReservationRepository) that abstract persistence into declarative query methods. Cross-cutting error handling is centralized in a GlobalExceptionHandler (@RestControllerAdvice) that translates exceptions into uniform JSON error responses. The three domain entities — User, Event, and Reservation — are mapped to relational tables, with Event holding a many-to-one foreign key to User (the organizer) and Reservation acting as a join entity with many-to-one relationships to both User and Event. 

The Android client is a conventional activity-based Android application. It uses Retrofit 2 with Gson serialization to call the backend, configured in ApiClient to point at the emulator's localhost alias in debug builds. The ApiService interface mirrors the backend's REST contract: login, register, list all events, list events by organizer, and create/update/delete events. Session persistence is handled locally through SessionManager, wihich stores the logged-in user's ID, name, email, phone, and role. On launch, WelcomeActivity checks session state and routes to either LoggedInActivity (customer view with event browsing, search, and filtering via EventAdapter) or HostDashboardActivity (host view with CRUD operations via HostEventAdapter and a dialog-based event form). Authentication screens (SignInActivity, SignUpActivity) support both email and phone number input modes and perform client-side validation before dispatching API calls. 

**Architecture Diagram**
![345_Arch_Diagram](https://github.com/user-attachments/assets/a9c209f8-2b35-4d87-8ed6-b178a049a046)


# System Design
// PLACEHOLDER
## Class Diagram
// PLACEHOLDER
**UML Class Diagram**
![345_Class_Diagram](https://github.com/user-attachments/assets/ba406e62-5df5-4b45-9f07-c01229f569d7)

## Sequence Diagrams
// PLACEHOLDER
**User Login**
<img width="6905" height="4505" alt="SD_UserLogin" src="https://github.com/user-attachments/assets/2e8e8d97-7b0b-43c1-89df-d40e1737abad" />

**User Registration**
<img width="7730" height="5005" alt="SD_UserRegistration" src="https://github.com/user-attachments/assets/258db2bd-9170-4f46-b4c7-d4b2b0309013" />

**Browse All Events**
<img width="5830" height="2755" alt="SD_BrowseEvents" src="https://github.com/user-attachments/assets/139a845f-b507-4eec-8d2a-78dc47efff39" />

**Host Adds Event**
<img width="8192" height="4044" alt="SD_AddEvent" src="https://github.com/user-attachments/assets/48e856c7-e9ee-4af3-8919-e24e675db21b" />

**Host Updates Event**
<img width="6422" height="3755" alt="SD_EditEvent" src="https://github.com/user-attachments/assets/246f2d98-fb03-4b62-ae8f-1402f8cf8fc4" />

**Host Deletes Event**
<img width="5192" height="3005" alt="SD_DeleteEvent" src="https://github.com/user-attachments/assets/cf2fe195-49e5-4342-a5d4-89ecddf85adb" />

**User Creates Reservation to an Event**
<img width="8192" height="3157" alt="SD_CreateRes" src="https://github.com/user-attachments/assets/9a074b56-3ce1-418b-8f50-cc0570fbbb17" />
