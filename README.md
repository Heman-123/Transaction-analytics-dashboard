## Transaction Analytics & Risk Monitoring Platform (Backend)

This is an enterprise-style **Transaction Analytics Dashboard** backend built with **Java, Spring Boot, and MySQL**.  
It is designed to look like a realistic banking / payments platform suitable for showcasing in interviews (e.g. JP Morgan internship).

### Key capabilities

- **Secure REST APIs** with JWT-based authentication and role-based access (Spring Security).
- **Transactions module** with rich filters (date, amount, status, channel, risk category, etc.).
- **Analytics module** for aggregations: volume/value by day/region/merchant, top merchants/customers, etc.
- **Risk / fraud module** with rule-based risk scoring and high-risk transaction queries.
- **Batch ingestion** of transactions (CSV import) with async/background processing (Spring features).
- **Scheduled reports** and metrics, with Spring Actuator for health and monitoring.

### How to run (development)

1. Install:
   - Java 17+
   - Maven 3.8+
   - MySQL 8+
2. Create a MySQL database:
   - `CREATE DATABASE transaction_analytics;`
3. Update `spring.datasource.username` and `spring.datasource.password` in `application.yml`.
4. From the project root, run:
   - `mvn spring-boot:run`
5. The API will be available at:
   - `http://localhost:8080`

You can now start adding:
- entities (e.g. `Transaction`, `Customer`, `Merchant`),
- repositories (`JpaRepository` + `JpaSpecificationExecutor`),
- service layer (business logic, risk scoring),
- controllers (REST APIs).


