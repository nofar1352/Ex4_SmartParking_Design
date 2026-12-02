# Smart Campus Parking - Exercise 5 Submission

## Team Details
* **Student 1:** [Nofar Anger] | [324848969]
* **Student 2:** [Ofir Haviv] | [326397668]
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 3-Layer System Architecture
* **Layer 1 (`ocsf.*`):** Core TCP sockets, server listener, per-client threads, object serialization and connection lifecycle.
* **Layer 2 (`braude-ocsf-plus`):** Reusable communication framework. Provides `EnhancedServer` (Command Dispatcher), `ClientSessionManager` (Unicast / Group Push / Broadcast + automatic disconnect cleanup), `EnhancedClient` (`CompletableFuture` + `onPush`), and `MessageEnvelope` (compile-time `Serializable` enforcement).
* **Layer 3 (`parking-common`):** Pure immutable `Serializable` DTO records (`ParkingSpotDTO`, `ReserveSpotRequest`, `ReleaseSpotRequest`) and `MessageType`.
* **Layer 3 (`parking-server` + MySQL 8.0):** `SmartCampusServer` + `JdbcParkingSpotRepository` implementing `ParkingSpotRepository` (Dependency Inversion Principle) with atomic Optimistic Locking (`WHERE version = ?`).
* **Layer 3 (`parking-client`):** `ParkingClientService` + `ConsoleClientApp` (zero MySQL dependency).

## Build & Run Instructions
1. Execute `ex5/sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `ex5/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and reload Maven modules.
3. Run JUnit 5 suites: `OcsfPlusFrameworkTest`, `ParkingServerIntegrationTest` (`5/5`), and `ParkingClientServiceTest`.
4. Before the live demo, ensure A-01 is AVAILABLE with version 1. If necessary, reset only this spot in the exercise database:
   ```sql
   UPDATE smart_campus_parking.parking_spots
   SET status = 'AVAILABLE', reserved_by = NULL, version = 1
   WHERE spot_id = 'A-01';
   ```
5. Live demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)` followed by `2. ConsoleClient - Student 1` and `3. ConsoleClient - Student 2`.
6. Enter `sub ZONE_A` in both clients. In Student 1, enter `reserve A-01 S101 1`. Student 2 should receive `[LIVE PUSH]` with status RESERVED and version 2.
7. In Student 2, enter `reserve A-01 S202 1` and expect `REJECTED [CONFLICT]`.
8. Enter `quit` in Student 2 and stop Student 1 using IntelliJ's Stop button. Verify `total connected: 0` on the server.
9. Refresh `parking_spots` in the Database Tool Window and capture the updated A-01 row (RESERVED, S101, version 2) before running tests again.

## Completed Implementation (TODO 1–5)
* **TODO 1–2:** Reservation and release handlers return OK on success, CONFLICT for failed reservations, and NOT_FOUND for failed releases.
* **TODO 3a:** Successful reservations and releases send SPOT_UPDATED notifications to the relevant zone group.
* **TODO 3b–3c:** ParkingClientService registers a typed push listener and delegates clean disconnection to EnhancedClient.
* **TODO 4:** Atomic optimistic locking prevents competing reservations from overwriting one another.
* **TODO 5:** Added the negative authorization integration test.

## Concurrency & AI Verification Summary
* **Concurrency Fix (`TODO 4`):** Replaced the vulnerable `Check-Then-Act` sequence with a single atomic conditional `UPDATE` (`SET version = version + 1 WHERE spot_id = ? AND status = 'AVAILABLE' AND version = ?`) leveraging InnoDB primary-key row locks, to be verified against 10 concurrent clients in `test04` (one OK, nine CONFLICT responses, version 2).
* **AI Workflows:** Used AI for Concurrency Code Review (`TODO 4`) and to generate the negative authorization test `test05_unauthorizedStudentCannotReleaseOthersSpot` (`TODO 5`), to be verified empirically in JUnit 5. The authorization test checks that S-2002 cannot release A-01 reserved by S-1001 and that the original reservation remains intact.

## Verification Checklist
Mark each item after confirming the actual test result in IntelliJ.
- [ ] `OcsfPlusFrameworkTest` (`braude-ocsf-plus`) - PASSED
- [ ] `ParkingServerIntegrationTest` (`test01`..`test05`, including AI-generated authorization test) - PASSED
- [ ] `ParkingClientServiceTest` (`parking-client`, no MySQL) - PASSED
