# ASP.NET Core and Backend Scenario-Based Interview Q&A

Ten practical scenarios rewritten from the uploaded interview material, with reliability, data-integrity and security corrections.

## 1. A large Excel export causes high memory usage and request timeouts. How would you improve it?

First measure where the time and memory are spent: database query, object materialization, workbook generation, response buffering or network transfer.

A streaming-oriented Excel library such as MiniExcel can reduce memory compared with libraries that build a large in-memory workbook object model. However, this source pattern is not fully streaming:

~~~csharp
var rows = await query.ToListAsync();
await stream.SaveAsAsync(rows);
~~~

ToListAsync materializes the entire result set before workbook generation. For very large reports:

1. Select only the required columns using an EF Core projection.
2. Use AsNoTracking for read-only data.
3. Use paging or an async row stream where supported by the chosen export library.
4. Avoid buffering the complete file in a MemoryStream when the library and hosting pipeline support safe response streaming.
5. Apply cancellation, export limits and background-job processing for very large reports.
6. Measure peak memory and response time with realistic data volumes.

Do not claim that changing the Excel library alone makes the entire pipeline streaming.

## 2. Mobile re-sync events create duplicate attendance or activity records. How do you prevent inconsistent summaries?

Separate raw event ingestion from the business rule that selects the summary status.

- Define an explicit priority table for business events (for example, an actual field visit may outrank a generic end-of-day closure).
- Make the rule deterministic: define what happens when two events have the same priority, such as latest event timestamp or a stable event ID.
- Make retries idempotent by using a client-generated event ID or unique business key.
- Enforce the appropriate uniqueness/integrity rule in the database where the business model allows it.
- Record the selected source event and rule outcome so reports are auditable.

Avoid relying only on the first item returned from an unordered list; database/query ordering must be explicit.

## 3. A modal form submits a selected foreign key, but saving fails. How do you handle it?

Validate in the UI for fast feedback, then validate again in the API because browser validation can be bypassed.

~~~csharp
if (!ModelState.IsValid)
    return ValidationProblem(ModelState);

bool exists = await db.Divisions
    .AnyAsync(x => x.Id == model.DivisionId, cancellationToken);

if (!exists)
    return BadRequest(new { Message = "The selected division is invalid." });
~~~

Keep the database foreign-key constraint as the final integrity boundary. The row could be deleted after the existence check, so handle DbUpdateException appropriately. Return a useful client error without exposing raw SQL/provider details.

## 4. A manager dashboard must show whether each direct report is on approved leave today. How do you query it?

Use a correlated existence check; EF Core commonly translates Any into SQL EXISTS. Use a start-inclusive/end-exclusive date range where the stored column includes a time component, and define the correct business timezone.

~~~csharp
var dayStart = businessDate.Date;
var dayEnd = dayStart.AddDays(1);

var rows = await db.Employees
    .AsNoTracking()
    .Where(e => e.ManagerId == managerId)
    .Select(e => new EmployeeStatusDto
    {
        EmployeeId = e.Id,
        EmployeeName = e.Name,
        IsOnLeave = db.LeaveRequests.Any(l =>
            l.EmployeeId == e.Id &&
            l.Status == "Approved" &&
            l.StartDate < dayEnd &&
            l.EndDate >= dayStart)
    })
    .ToListAsync(cancellationToken);
~~~

Confirm the model's date-range semantics (single-day leave, inclusive end date, half-days, timezones) before adopting the predicate. Add supporting indexes based on the actual execution plan.

## 5. You need to add nullable audit columns to a production table without breaking the currently deployed application. What is a safe rollout?

Use an expand-and-contract migration:

1. Add the new columns as nullable with no breaking default requirement.
2. Deploy application code that can read/write both the old and new schema safely.
3. Backfill historical records in batches if required.
4. Validate completeness and business rules.
5. If the field must become mandatory, deploy compatible code first, backfill, then add NOT NULL or another constraint in a later migration.
6. Keep rollback compatibility in mind; do not drop old columns while old application instances may still be running.

For EF Core, update the entity/DTO nullability to match the database and run migrations through a controlled deployment process.

## 6. A third-party microservice intermittently times out. How do you make your API resilient?

Use a configured HttpClient with timeout, retry and circuit-breaker policies. In modern .NET, Microsoft.Extensions.Http.Resilience provides standard resilience handlers.

~~~csharp
builder.Services
    .AddHttpClient("ExternalService")
    .AddStandardResilienceHandler();
~~~

Important safeguards:
- Retry only transient failures.
- Retry only operations that are safe to repeat. For a non-idempotent POST, use an idempotency key or redesign the operation before retrying.
- Use bounded retries with backoff and jitter.
- Set an overall timeout and respect CancellationToken.
- Add telemetry for attempts, latency, failures and circuit state.
- Do not blindly retry every 4xx or every server error.

## 7. Two users read a balance of 100 and update it at the same time. How do you prevent lost updates?

Use optimistic concurrency. In SQL Server, a rowversion column can be configured as an EF Core concurrency token.

~~~csharp
public sealed class Account
{
    public int Id { get; set; }
    public decimal Balance { get; set; }

    [Timestamp]
    public byte[] RowVersion { get; set; } = [];
}
~~~

On SaveChanges, EF Core includes the original rowversion in the update condition. If another transaction changed the row, the update affects no row and EF Core throws DbUpdateConcurrencyException. Catch it and ask the user to reload/reconcile, or implement a deliberate retry/merge rule. Do not silently overwrite the latest balance.

## 8. You must call asynchronous database code from a legacy synchronous method. How do you avoid deadlocks and thread-pool starvation?

The preferred solution is to make the call chain asynchronous end-to-end and return Task/Task<T> to the caller. Avoid .Result, .Wait() and GetAwaiter().GetResult() in normal request processing because blocking threads while I/O is pending can cause thread-pool starvation; older synchronization contexts can also deadlock.

ASP.NET Core does not have the classic ASP.NET request SynchronizationContext by default, but sync-over-async can still consume request threads and reduce throughput. Do not wrap I/O-bound work in Task.Run as a substitute for async I/O. If a truly synchronous boundary cannot yet be changed, isolate it, document the trade-off and plan to remove it.

## 9. A search on UserId and CreatedAt is slow on a table with millions of rows. What would you investigate?

1. Capture the actual execution plan and query metrics (logical reads, CPU and duration).
2. Confirm predicates are sargable and compare compatible data types.
3. Check statistics, cardinality estimates and data distribution.
4. Evaluate a composite index matching the query pattern.

~~~sql
CREATE NONCLUSTERED INDEX IX_Orders_UserId_CreatedAt
ON dbo.Orders (UserId, CreatedAt)
INCLUDE (Status, OrderTotal);
~~~

The key order depends on equality/range predicates and ordering. INCLUDE can cover selected columns but increases storage and write cost. Validate the index against representative workload rather than assuming it is optimal.

## 10. Users can submit comments containing HTML and script tags. How do you prevent XSS?

For plain-text comments, keep content as text and rely on contextual output encoding when rendering. Do not render untrusted content as raw HTML.

If the product explicitly supports rich HTML:
- Sanitize with a maintained allow-list HTML sanitizer.
- Restrict allowed tags, attributes, URL schemes and CSS.
- Encode output for the correct HTML/attribute/JavaScript context.
- Use Content Security Policy as defence in depth.
- Keep validation and authorization on the server.

Disabling request validation or using Html.Raw is not an XSS fix. SQL parameterization protects against SQL injection, not HTML/script injection.

## Official references

- [ASP.NET Core HTTP resilience](https://learn.microsoft.com/dotnet/core/resilience/http-resilience)
- [EF Core optimistic concurrency](https://learn.microsoft.com/ef/core/saving/concurrency)
- [EF Core asynchronous programming](https://learn.microsoft.com/ef/core/miscellaneous/async)
- [ASP.NET Core middleware](https://learn.microsoft.com/aspnet/core/fundamentals/middleware)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
