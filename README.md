# Smart Campus Parking - Exercise 5 Submission

## Team Details
* **Student 1:** Yaakov Fumm
* **Student 2:** Segev Morag
* **Student 3:** Gal Florenthal
* **Submission Date:** 02.12.2026
* **Repository:** https://github.com/JacoobJacoob/EX5-Shitot
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 3-Layer System Architecture
* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched). Provides `EnhancedServer` (Command Dispatcher), `ClientSessionManager` (Unicast / Group Push / Broadcast + automatic disconnect cleanup), `EnhancedClient` (`CompletableFuture` + `onPush`), and `MessageEnvelope` (compile-time `Serializable` enforcement).
* **Layer 3 (`parking-common`):** Pure immutable `Serializable` DTO records (`ParkingSpotDTO`, `ReserveSpotRequest`, `ReleaseSpotRequest`) and `MessageType`.
* **Layer 3 (`parking-server` + MySQL 8.0):** `SmartCampusServer` + `JdbcParkingSpotRepository` implementing `ParkingSpotRepository` (Dependency Inversion Principle) with atomic Optimistic Locking (`WHERE version = ?`).
* **Layer 3 (`parking-client`):** `ParkingClientService` + `ConsoleClientApp` (zero MySQL dependency).

## Implemented TODOs
| TODO | File | Change |
|---|---|---|
| 1 | `SmartCampusServer.handleReserveSpot` | `payloadAs(ReserveSpotRequest)` → `repository.reserveSpot(...)` → `CONFLICT` if empty, else `OK` |
| 2 | `SmartCampusServer.handleReleaseSpot` | `payloadAs(ReleaseSpotRequest)` → `repository.releaseSpot(...)` → `NOT_FOUND` if empty, else `OK` |
| 3a | `SmartCampusServer` (both handlers) | `getSessionManager().sendToGroup(updated.zoneName(), MessageEnvelope.push(SPOT_UPDATED, updated))` before returning `OK` |
| 3b | `ParkingClientService.onSpotUpdated` | `client.onPush(SPOT_UPDATED, env -> listener.accept(env.payloadAs(ParkingSpotDTO.class)))` |
| 3c | `ParkingClientService.disconnect` | `client.disconnect()` (fails pending futures; server removes client from all groups) |
| 4 | `JdbcParkingSpotRepository.reserveSpot` | Single atomic optimistic-locking `UPDATE` (see below) |
| 5 | `ParkingServerIntegrationTest` | `test05_unauthorizedStudentCannotReleaseOthersSpot` |

## Build & Run Instructions
1. Execute `ex5/sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `ex5/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and reload Maven modules.
3. Run JUnit 5 suites: `OcsfPlusFrameworkTest`, `ParkingServerIntegrationTest` (`5/5`), and `ParkingClientServiceTest`.
4. Live demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)` followed by `2. ConsoleClient - Student 1` and `3. ConsoleClient - Student 2`.

## Concurrency & AI Verification Summary
* **Concurrency Fix (`TODO 4`):** Replaced the vulnerable `Check-Then-Act` sequence with a single atomic conditional `UPDATE` (`SET version = version + 1 WHERE spot_id = ? AND status = 'AVAILABLE' AND version = ?`) leveraging InnoDB primary-key row locks, verified against 10 concurrent clients in `test04` (before: 10 winners; after: 1 `OK`, 9 `CONFLICT`, version `1 -> 2`).
* **AI Workflows:** Used AI for Concurrency Code Review (`TODO 4`) and to generate the negative authorization test `test05_unauthorizedStudentCannotReleaseOthersSpot` (`TODO 5`), verified empirically in JUnit 5. The test was refined to also assert the version stays `2` and the rejection carries an error message.
* **Known limitation:** authorization trusts the client-supplied `studentId`; a real system would bind the student identity to the connection at login.

## Verification Checklist
- [x] `OcsfPlusFrameworkTest` (`braude-ocsf-plus`) - PASSED
- [x] `ParkingServerIntegrationTest` (`test01`..`test05`, including AI-generated authorization test) - PASSED
- [x] `ParkingClientServiceTest` (`parking-client`, no MySQL) - PASSED
