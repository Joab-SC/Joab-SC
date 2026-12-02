# Hi, I'm Joab Suárez

I'm a seventh-semester Systems and Computing Engineering student at Universidad del Quindío in Armenia, Colombia. I build backend applications with Java, Spring Boot, and SQL. My main interests are business logic, relational databases, and software architecture.

I'm open to junior software engineering roles and internships, including university placements. I'm available full-time during university breaks. During the semester, I can generally commit around 36 hours per week, with flexibility depending on the role and my class schedule.

[Connect with me on LinkedIn](https://www.linkedin.com/in/joab-leandro-suarez-correa-6368361a9)

## Featured projects

### Skyline · Flight booking platform

**Overview**

Laura Duarte and I built a platform where airlines publish scheduled flight legs and travelers combine them into one-way or round-trip bookings. A traveler can search for connections, select seats, add baggage, and pay before the reservation expires. The backend is a Java 21 and Spring Boot REST API built with hexagonal architecture, with Angular on the frontend.

**My contribution**

I implemented baggage and extra-service pricing and the payment workflow. The booking records each payment attempt, and an approved result from the simulated gateway confirms the reservation. The application accesses the gateway through a `PaymentGateway` interface, keeping the booking rules independent of the payment provider.

I also built the flight search filters and cache, wrote JPA adapters for airlines, flight legs, flights, and bookings, and implemented JWT-based permissions so airline staff can manage only their own airline’s resources. I connected itinerary selection, the seat map, and payment confirmation to the API and handled deployment.

[Live demo](https://skyline-web-nu.vercel.app/) · [Backend and team contributions](https://github.com/Joab-SC/skyline#team-contributions) · [Payment workflow](https://github.com/Joab-SC/skyline/blob/main/docs/use-cases/pay-booking.md) · [Frontend](https://github.com/LauraDuarte720/skyline-web)

### UQDelivery · Urban parcel delivery

**Overview**

UQDelivery is a web application for managing parcel shipments across three roles: sender, courier, and administrator. Senders can request a quote before creating a shipment. The application uses Spring Boot, Angular, and PostgreSQL.

**My contribution**

I helped decide how to price deliveries. We needed a practical distance estimate for each quote, and integrating road-by-road routing would have added more work than the project required. We used the Haversine formula to calculate the distance between city coordinates, then applied a configurable factor to approximate road travel. The backend combines that estimate with the parcel weight and a base fee. It saves the quoted price with the shipment so later rate changes do not affect existing orders.

I also deployed the application end to end: the Spring Boot API on Render, the Angular frontend on Vercel, and PostgreSQL on Neon.

[Live demo](https://uq-delivery.vercel.app/) · [Source code](https://github.com/Joab-SC/UQDelivery) · [Pricing rules](https://github.com/Joab-SC/UQDelivery/blob/main/CLAUDE.md) · [Deployment guide](https://github.com/Joab-SC/UQDelivery/blob/main/docs/despliegue.md)

## Open source

### Apache Fineract · Client validation

**Overview**

I submitted two pull requests to Apache Fineract to move client validation out of domain entities and into a dedicated validator. The refactor needed to preserve the error codes, messages, and validation order that existing API clients rely on.

**My contribution**

- Moved creation checks for `ClientNonPerson` into `ClientDataValidator` and added tests for valid inputs, individual errors, and both errors occurring in the same request. [PR #7064](https://github.com/apache/fineract/pull/7064)
- Extended the refactor to client names, dates, and activation. I added tests that check the specific errors returned and verify that downstream operations are skipped when validation fails. [PR #7118](https://github.com/apache/fineract/pull/7118)

## More projects

### PropTech · Real estate operations simulator

**Overview**

Laura and I built a Java and Spring Boot application for managing property listings, visits, sales, and rentals. The backend uses custom in-memory data structures to organize records and analyze how clients interact with listings.

**My contribution**

I built the domain model and in-memory repositories, implemented visit rescheduling, and added the rules that mark a property as sold or rented when a deal closes. I also extended the graph-based analysis to answer three questions: which listings are similar, which clients might be interested in an agent’s properties, and how interest shifts between geographic areas.

[Source code](https://github.com/LauraDuarte720/propTech) · [Team contributions](https://github.com/LauraDuarte720/propTech#team-contributions)

### Book Your Stay · Accommodation booking

**Overview**

Laura and I built a JavaFX desktop application for booking houses, apartments, and hotel rooms in Colombia. Guests can search for accommodation, pay from an in-app wallet, and receive a PDF invoice. Property administrators manage listings, rooms, and discounts and can review occupancy and revenue.

**My contribution**

I built the core domain model, repositories, and reservation service, including the ability to book an individual hotel room. I connected property search to the catalog and implemented PDF invoice delivery by email. The main demo uses serialized files, and I developed a separate MySQL persistence implementation that readers can explore alongside it.

[Source code](https://github.com/LauraDuarte720/empresaalojamiento) · [Team contributions](https://github.com/LauraDuarte720/empresaalojamiento#team-contributions) · [MySQL implementation](https://github.com/LauraDuarte720/empresaalojamiento/tree/master-db)

### Hackathon Platform · Distributed Elixir application

**Overview**

A command-line platform where hackathon participants form teams, submit project updates, exchange messages, and receive mentor feedback. Participants, mentors, and administrators have different commands available to them.

**My contribution**

I built this project jointly with Laura. We split the application across two Erlang nodes: the client reads commands and sends requests, while the server processes team, project, and messaging operations and persists records to CSV. This gave me hands-on experience following a request across a process boundary, from a terminal command on one node to a change in application state on another.

[Source code and setup](https://github.com/Joab-SC/hackaton) · [Development history](https://github.com/Joab-SC/hackaton/commits)

## Technologies I've worked with

- **Backend** — Java, Spring Boot, Spring Data JPA, Hibernate, JDBC, REST APIs, JWT authentication
- **Databases** — PostgreSQL, MySQL, Microsoft SQL Server, Oracle Database
- **Testing and development** — JUnit, Git, Gradle, Maven, Docker, Docker Compose
- **Web and desktop** — Angular, TypeScript, JavaFX
- **Deployment** — Render, Vercel, Neon
- **Other languages** — Elixir and Python

## Currently learning

- Advanced T-SQL and database development with SQL Server and Azure SQL
- Cloud infrastructure on Oracle Cloud Infrastructure, starting with identity, access policies, and compartments
- Advanced algorithms for [competitive programming in Python](https://github.com/Joab-SC/Competitive-Programming)

## Languages

Spanish (native) · English (B2) · German (A2)
