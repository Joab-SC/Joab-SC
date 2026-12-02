# Hi, I'm Joab Suárez

I'm a seventh-semester Systems and Computing Engineering student at Universidad del Quindío in Armenia, Colombia. I build backend applications with Java, Spring Boot, and SQL. I especially enjoy modeling business rules and deciding how an application should store and use its data.

I'm open to junior backend roles and internships. I'm available full-time during university breaks and around 36 hours per week during the semester, depending on my class schedule.

[Connect with me on LinkedIn](https://www.linkedin.com/in/joab-leandro-suarez-correa-6368361a9)

## Selected projects and open-source work

### Skyline · Flight booking platform

Laura Duarte and I built Skyline, a flight booking platform where travelers can search for direct and connecting flights, reserve seats, and complete a simulated checkout. We built the backend with Java 21 and Spring Boot using hexagonal architecture, and the frontend with Angular.

[Live demo](https://skyline-web-nu.vercel.app/) · [Payment workflow](https://github.com/Joab-SC/skyline/blob/main/docs/use-cases/pay-booking.md) · [Backend and team contributions](https://github.com/Joab-SC/skyline#team-contributions)

### Apache Fineract · Open-source contributions

**Overview**  
I submitted two pull requests to move client validation out of domain entities while preserving the error codes, messages, and validation order that existing API clients rely on.

**My contribution**  
In the first PR, I moved the checks for creating a `ClientNonPerson` into a dedicated validator and added tests for requests that break more than one rule. In the second, I extended the refactor to client names, dates, and activation, with tests that verify which error the caller receives and that processing stops when validation fails.

[PR #7064 · ClientNonPerson validation](https://github.com/apache/fineract/pull/7064) · [PR #7118 · Client validation](https://github.com/apache/fineract/pull/7118)

### PropTech · Real estate operations simulator

Laura Duarte and I built a Java and Spring Boot application that follows a property from listing and visits through sale or rental. We used custom in-memory data structures and graph analysis to recommend properties, identify potential clients for agents, and track shifts in interest across geographic areas.

[Source code and team contributions](https://github.com/LauraDuarte720/propTech#team-contributions) · [Follow a recommendation through the code](https://github.com/LauraDuarte720/propTech#follow-a-recommendation-through-the-code)

### UQDelivery · Urban parcel delivery

**Overview**  
A team project built with Spring Boot, Angular, and PostgreSQL. Senders get a quote and create shipments, couriers handle deliveries, and administrators manage rates.

**My contribution**  
I helped design the pricing rule. We estimate road distance from city coordinates using the Haversine formula and an adjustable factor, then calculate the quote using distance, parcel weight, and a base fee. Each shipment keeps its quoted price when rates change. I also deployed the API on Render, the frontend on Vercel, and PostgreSQL on Neon.

[Live demo](https://uq-delivery.vercel.app/) · [Source code](https://github.com/Joab-SC/UQDelivery) · [Relational data model](https://github.com/Joab-SC/UQDelivery/blob/main/docs/general/modelo-datos/diagrama-er.md)

### Hackathon Platform · Distributed Elixir application

Laura Duarte and I built a command-line platform where hackathon participants form teams, submit project updates, exchange messages, and receive mentor feedback. We built the client and server in Elixir, running them on separate Erlang nodes. This was my first time working through what a server does: when a participant sends a chat message, the client forwards the request, and the server processes it and saves the message. Tracing that flow helped me understand how several clients share application state.

[Source code and two-node setup](https://github.com/Joab-SC/hackaton)

### Book Your Stay · Accommodation booking

Laura Duarte and I built a JavaFX desktop application for booking houses, apartments, and individual hotel rooms in Colombia. We built room-level booking and PDF invoice delivery by email. A separate branch uses MySQL alongside the file-based demo.

[Source code](https://github.com/LauraDuarte720/empresaalojamiento) · [MySQL implementation](https://github.com/LauraDuarte720/empresaalojamiento/tree/master-db)

## Technologies I've worked with

- **Backend and testing** — Java, Spring Boot, Spring Data JPA, Hibernate, JDBC, JUnit
- **Databases** — PostgreSQL, MySQL, SQL Server, Oracle Database
- **Development and deployment** — Git, Maven, Gradle, Docker Compose, Render, Vercel, Neon
- **Other languages and frameworks** — Elixir, Python, TypeScript, Angular, JavaFX

## Currently learning

- Advanced T-SQL and database development with SQL Server and Azure SQL
- Cloud infrastructure on Oracle Cloud Infrastructure, starting with identity and access policies
- Graph algorithms and problem-solving techniques through [competitive programming in Python](https://github.com/Joab-SC/Competitive-Programming)

## Languages

Spanish (native) · English (B2) · German (A2)
