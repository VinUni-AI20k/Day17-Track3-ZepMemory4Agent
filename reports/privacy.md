# Privacy Drill Evidence

The benchmark reports were saved before this drill.

## Delete `minh-lab17`

```text
Deleting user-scoped memory for 'minh-lab17'...
Redis keys deleted: 0
Zep user absent: True
Redis user keys remaining: 0
Shared semantic KB remains intact because it stores domain knowledge, not user PII.
```

## Verify-only

```text
Zep user absent: True
Redis user keys remaining: 0
Shared semantic KB remains intact because it stores domain knowledge, not user PII.
```

Result: user-scoped Zep memory was deleted and Redis had no remaining keys for the user. The standalone semantic graph was intentionally preserved.
