# Eliminating N+1 Queries in `GetHealthDashboard`

## Context

`GetHealthDashboard` aggregates care profiles, events, recommendations, tasks, and user entitlements. This includes data consumed by dependent sections such as the weather widget.

## Root Cause

Dashboard sections issued repeated queries per entity or section. Dependent widgets also performed duplicate reads of user entitlements, increasing database command counts as the number of plants grew.

## Changes Made

- Batched data retrieval through `PlantHealthScoreCounts`.
- Introduced shared entitlement reads through `IUserEntitlementReader` / `UserEntitlementReader` and passed them to `DashboardService` / `PlantHealthScoreService`.
- Updated `IPlantHealthScoreService` to match the revised flow.
- Added regression coverage and SQLite command-counting tests in `SplitQueryTests`, `DashboardServiceTests`, and test helpers.

## Verification

- SQLite tests covered dashboards with 0, 1, 2, and 10 plants. The 2- and 10-plant cases each executed **9 SQL commands**.
- The full test suite reported **3,355 passed, 3 skipped, and 0 failed**. This is the result from before documentation cleanup.

## Takeaways

- Measure SQL command counts, not latency alone, to expose query growth reliably.
- Raise shared reads to the orchestrator so dependent services and widgets can reuse them.
- Document target-framework exceptions explicitly: the dedicated `MigrationTest` project targets `net8.0` while the rest of the project targets .NET 10.0.
