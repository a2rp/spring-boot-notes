# 15. Transactions and Data Integrity

## Treat a use case as one unit

A transaction groups database operations so they succeed together or roll back together. If transferring money debits one account but fails before crediting the other, the database must not keep a half-finished transfer.

In Spring, place transaction boundaries around service use cases:

~~~java
@Service
class TransferService {
    private final AccountRepository accounts;

    TransferService(AccountRepository accounts) {
        this.accounts = accounts;
    }

    @Transactional
    void transfer(long fromId, long toId, BigDecimal amount) {
        Account from = accounts.findById(fromId).orElseThrow();
        Account to = accounts.findById(toId).orElseThrow();
        from.withdraw(amount);
        to.deposit(amount);
    }
}
~~~

The transaction commits when the method completes successfully and rolls back for configured failures. Exact rollback rules depend on exception types and configuration. Validate positive amounts and sufficient funds in the service. Database constraints still matter.

Transactions usually work through Spring proxies, so calling a transactional method from another method on the same object can bypass the proxy. Keep boundaries clear and test rollback behavior.

## Exercises and answers

1. Why use one transaction for a transfer? Answer: both account changes must commit or neither should.
2. Where should the transaction boundary usually live? Answer: around the service use case.
3. Does @Transactional replace validation? Answer: no; it controls atomicity, not business correctness.

## Challenge: prevent a negative transfer

Answer: reject amount <= 0 before modifying either account. Load both accounts inside the transaction, verify available funds, apply both changes, and test that an exception leaves balances unchanged.
