# 23. Scheduled Tasks and Background Jobs

## Learning goals

A scheduled task runs at a time or interval without an HTTP request. Common examples include deleting expired temporary data, refreshing a cache, or sending reminders. This chapter introduces Spring scheduling, fixed delay versus fixed rate, reliability concerns, and testing a job's work separately from its timer.

## Enable scheduling and define a job

~~~java
@Configuration
@EnableScheduling
class SchedulingConfiguration {}

@Component
class ReminderJob {
    private final ReminderService reminders;

    ReminderJob(ReminderService reminders) {
        this.reminders = reminders;
    }

    @Scheduled(fixedDelayString = "${app.reminders.delay:60000}")
    void sendDueReminders() {
        reminders.sendDueReminders();
    }
}
~~~

`@EnableScheduling` turns on scheduled-method processing. `fixedDelay` measures the wait after the previous invocation completes. `fixedRate` targets a time interval between starts. A cron expression can represent calendar schedules. These options have different overlap behavior depending on the scheduler and configuration; choose one intentionally. Make the schedule and timezone explicit when local clock changes matter.

Keep the scheduled method small. Delegate work to a service so the logic can be tested without waiting for a timer. Add a batch limit so one run cannot load an unbounded number of records. Log the number processed, duration, and safe failure details.

## Understand multiple application instances

If the application runs three replicas and each has the same scheduled method, all three may run the job. That can send duplicate email or process the same record more than once. A local in-memory scheduler is not a distributed job queue. If duplicate work is harmful, use a distributed lock, database claim/lease pattern, queue, or dedicated scheduler appropriate to the workload.

Even with one instance, a process can crash after performing an external effect but before recording success. Design work to be idempotent where possible: processing the same item twice should not duplicate the result. Use unique operation keys and explicit status transitions.

## Handle long-running work

Do not start an unbounded number of threads. Configure a bounded task executor for asynchronous work and decide how to handle queue saturation. Background jobs should have time limits, retries for transient failures, and visibility into stuck or failed items. For durable jobs that must survive restarts, store job state or use a durable queue instead of relying only on an in-memory executor.

## Example: cleanup by cutoff

A daily cleanup service can query rows older than a cutoff, process a bounded page, and delete only eligible temporary records. Use a stable timezone and retention rule. Make the action safe to rerun; a second run should simply find no already-deleted records.

## Exercises

1. How does fixed delay differ from fixed rate?
2. Why might one scheduled method run three times in a three-replica deployment?
3. What does idempotent processing mean?
4. Why should a cleanup task use a cutoff and a batch limit?
5. What is safer for a critical durable job: an in-memory queue or persistent job state?

### Answers

1. Fixed delay waits after the prior invocation completes; fixed rate schedules by time between starts.
2. Each application instance may create its own local scheduler and invoke the method.
3. Repeating the same work produces no duplicate harmful effect.
4. The cutoff makes eligibility clear, and a batch limit bounds database and memory work.
5. Persistent state or a durable queue, because in-memory work can disappear on process restart.

## Challenge: schedule a daily expiry cleanup

Design a cleanup that deletes expired temporary records every day. Include timezone, duplicate execution, batch size, logs, and tests.

### Challenge answer

Choose a documented timezone (often UTC for server jobs), configure a daily schedule, and have a service select records whose expiry is before the current injected clock time. Process a bounded batch and make deletion safe to repeat. If multiple replicas run, use a distributed lock or atomically claim records. Log count, duration, and failure category without personal data. Unit-test cutoff selection with a fixed Clock and integration-test deletion against an isolated database. Test that a second run does not cause incorrect effects.

## Key takeaways

- Scheduling triggers a method; the business work belongs in a service.
- Fixed delay, fixed rate, and cron represent different schedules.
- Multiple instances can duplicate local scheduled work.
- Bound batches, make operations retry-safe, and expose metrics/logs.
- Use durable job storage when work must survive restarts.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
