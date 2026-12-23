Hi, I'm Kamogelo Sekati
I'm a full-stack and Android developer based in Boksburg, Gauteng. I care about software that works under real conditions — poor connectivity, high-volume trading, and money that has to reconcile correctly.

What I'm building
MySpazaPOS — a live three-client Point of Sale platform for South African spaza shops. One Spring Boot 3.4 REST API serves a Thymeleaf web dashboard, a Java Swing desktop till and a native Android till. I'm the sole developer, end to end: architecture, secure backend, payments, offline-first clients, CI/CD and deployment.

The problems worth solving in it:

Offline-first sync. Both tills use durable offline queues (file-per-sale, atomic temp-and-move writes, keyed on idempotency key) so shops keep trading when connectivity drops. The sync service separates retryable failures (5xx, network) from terminal ones (4xx).

Transactional money logic. All pricing lives in one transactional service with server-side pricing, pessimistic row locking on stock, and idempotency keys — which fixed a real bug where the desktop till trusted client-supplied totals and recorded full baskets as R0.00.

Production security. Spring Security filter chain with JWT auth, rate limiting, account-status enforcement, BCrypt hashing, lockout policy, hashed reset tokens, plus CSP and frame-options hardening and log hygiene to keep customer PII out of logs.

Schema discipline. Flyway migrations V1–V10 across roughly 30 entities, with ddl-auto=validate in production so Hibernate can never mutate a live schema.

Payments. PayFast subscriptions end to end — signature generation, checkout, ITN webhook handling, lifecycle monitoring and proration on upgrades.

Stack
Java 21 · Spring Boot 3.4 · Spring Security · JPA/Hibernate · MySQL · Flyway · Maven · Thymeleaf · Apache Kafka · Java Swing · FlatLaf · OkHttp · Gson · Android (Java, Jetpack CameraX, WorkManager, Material 3, ML Kit, Bluetooth ESC/POS) · React · Codemagic CI/CD · Linux

Certifications
CompTIA Security+ (2025) · CompTIA A+ (2024)

Elsewhere
Portfolio: kamogelo.exceptionio.co.za · Product: myspazapos.co.za · Email: kamogelosekati16@gmail.com

