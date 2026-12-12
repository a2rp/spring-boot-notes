# 15. Transactions and Data Integrity

## Learning goals

Transactions protect related database changes. This chapter explains atomicity, the service-layer transaction boundary, rollback behavior, database constraints, and a safe way to reason about a multi-step operation.

## Why transactions exist

Suppose a transfer moves 25.00 from one account to another. The application must subtract from one account and add to the other. If the first change succeeds and the second fails, money appears to disappear. A transaction groups both changes so the database commits all of them or rolls all of them back.

The ACID terms describe common transaction guarantees: atomicity (all or nothing), consistency (rules remain true), isolation (concurrent work does not create invalid intermediate results), and durability (committed data survives according to database guarantees). Databases implement details differently, but the ideas help you reason about correctness.

## Put a transaction around a use case

~~~java
@Service
class TransferService {
    private final AccountRepository accounts;

    TransferService(AccountRepository accounts) {
        this.accounts = accounts;
    }

    @Transactional
    void transfer(long fromId, long toId, BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }

        Account source = accounts.findById(fromId).orElseThrow();
        Account target = accounts.findById(toId).orElseThrow();
        source.withdraw(amount); // throws if funds are insufficient
        target.deposit(amount);
    }
}
~~~

The transaction boundary belongs around the service use case because it includes the complete business operation. The repository methods participate in the same transaction. If a runtime failure escapes, Spring's transaction management normally rolls back by default. Checked-exception rollback behavior can differ; configure rollback rules deliberately and consult the version-specific documentation.

## What should happen inside a transaction?

Keep transactions focused and relatively short. Validate simple input before making changes. Load and update the required database records inside the boundary. Avoid waiting on a slow external HTTP service while holding database locks; a remote service can be unavailable and unnecessarily extend the transaction. For workflows spanning a database and a remote system, use an explicit reliability pattern such as an outbox or saga rather than assuming one local database transaction covers both.

Spring usually applies transaction behavior through a proxy. A call from one bean to another bean crosses the proxy. A method calling another @Transactional method on the same object can bypass that proxy, so do not assume every self-invocation creates a new transaction. Put transaction boundaries on public use-case methods and test the behavior.

## Transactions do not replace constraints

A transaction makes a set of operations atomic, but it does not automatically encode every rule. Use database constraints for durable invariants:

- NOT NULL for a required column.
- UNIQUE for a value such as an ISBN that must not repeat.
- Foreign keys for valid relationships.
- Check constraints for simple ranges where supported.

Application checks make errors understandable; database constraints protect against concurrency and alternate writers. Handle constraint violations and translate them into an appropriate safe response, often 409 Conflict for a duplicate.

## Example rollback test idea

Start with balances 100 and 20. Attempt to transfer 30 from the first account. The service should throw due to insufficient funds; after the transaction rolls back, balances should still be 100 and 20. Integration tests against a test database verify persistence behavior more reliably than a mock-only test.

## Exercises

1. What does atomicity mean?
2. Where is a good transaction boundary for an account transfer?
3. Why should a transaction avoid waiting for an external API response?
4. Does @Transactional validate that an amount is positive?
5. Why keep a unique database constraint if the service checks for duplicates?

### Answers

1. All operations in the transaction commit together or the transaction rolls back together.
2. Around the service method that performs the complete transfer use case.
3. The network may be slow or fail, holding database resources and locks for too long.
4. No. The service or input-validation layer must enforce business rules.
5. Concurrent requests or other database writers can bypass a prior application check; the database constraint is the final guard.

## Challenge: implement and verify a transfer

Implement a transfer between two accounts. Reject zero/negative amounts and insufficient funds. Verify that any failure leaves both balances unchanged.

### Challenge answer

Validate that amount is positive, then load both accounts and apply the debit and credit within one service-level transaction. Have `withdraw` throw a runtime domain exception if the balance is too low. Write an integration test that saves two accounts, attempts an invalid transfer, catches the expected failure, reloads both accounts in a new transaction, and asserts that neither balance changed. Also test a successful transfer and verify that the total of both balances is unchanged.

## Key takeaways

- A transaction groups related database changes into one all-or-nothing operation.
- Put the boundary around a service use case and keep it short.
- External HTTP calls are not included in a local database transaction.
- Database constraints protect durable rules and race conditions.
- Test rollback and commit behavior against a test database.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/); [Spring Boot SQL data access](https://docs.spring.io/spring-boot/reference/data/sql.html)
