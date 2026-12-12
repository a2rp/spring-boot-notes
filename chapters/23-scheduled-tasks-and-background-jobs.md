# 23. Scheduled Tasks and Background Jobs

## Run work on a schedule

A scheduled task can periodically clean temporary data or refresh a cache. Enable scheduling once and mark a method with @Scheduled. Cron expressions are easy to misread, so document the intended time and timezone.

~~~java
@Configuration
@EnableScheduling
class SchedulingConfig {}

@Component
class ReminderJob {
    @Scheduled(fixedDelayString = "${app.reminder.delay:60000}")
    void runAfterPreviousCompletes() {
        // perform a short, repeatable task
    }
}
~~~

fixedDelay waits after the prior run completes; fixedRate measures time between starts. A long task may overlap with a fixed rate, depending on the scheduler. In multiple application instances, each instance may execute the same scheduled method. Use a distributed lock or a job platform when duplicate execution is harmful.

Background work should be observable, bounded, and safe to retry. Do not use an in-memory queue when jobs must survive a process restart.

## Exercises and answers

1. fixedDelay versus fixedRate? Answer: delay starts counting after completion; rate targets intervals between starts.
2. What happens if three replicas run the same scheduler? Answer: each may execute it, causing duplicate work.
3. Why make a job idempotent? Answer: safe repetition prevents duplicate effects after retries or restarts.

## Challenge: daily cleanup

Plan a daily cleanup job that deletes expired temporary records. Answer: use a timezone-explicit schedule, delete only records older than a documented cutoff, batch the work, log counts and failures, and protect against duplicate runs across replicas.
