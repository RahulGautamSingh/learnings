## @@index[,]
```prisma
model SomeModel {

id
email
deleted

@@index [email, deleted]
}
```

<details>
  <summary> Details </summary>

```
1. What? creates a database index on the combination of the email and deleted fields.

2. Why it exists Indexes make queries faster
Without an index → database scans everything (slow)
With an index → database jumps directly to matching rows (fast)

3. Order matters.
This index helps for:
WHERE email = ?
WHERE email = ? AND deleted = ?
But not as effective for:
WHERE deleted = ? (because email is first)


```
</details>
