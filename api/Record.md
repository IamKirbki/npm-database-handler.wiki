# Record

Represents a single database row with CRUD operations.

```typescript
const user = new Record<User>('users', {
  name: 'Alice',
  email: 'alice@example.com'
});

await user.Insert();
```

## Creating Records

```typescript
// Basic record
const user = new Record<User>('users', {
  name: 'Bob',
  email: 'bob@example.com'
});

// With named adapter
const event = new Record('events', {
  name: 'user_login',
  timestamp: new Date()
}, 'analytics');
```

**Constructor:** `new Record(table, values, adapter?)`

## Accessing Values

```typescript
const user = await usersTable.Record<User>({ where: { id: 1 } });

console.log(user.values.name);    // 'Alice'
console.log(user.values.email);   // 'alice@example.com'

// Read-only access - use Update() to persist changes
```

## Methods

### Insert()

Inserts the record and updates with auto-generated values (like IDs).

```typescript
const user = new Record<User>('users', {
  name: 'Alice',
  email: 'alice@example.com'
});

await user.Insert();
console.log(user.values.id); // Auto-generated ID
```

### Update()

Updates the record in the database.

```typescript
await user.Update(
  { name: 'Alice Smith', email: 'alice.smith@example.com' },
  { id: user.values.id }
);
```

### Delete()

Deletes the record. Automatically performs soft delete if `deleted_at` column exists.

```typescript
await user.Delete({ id: user.values.id });
```

### toJSON()

Converts to plain JavaScript object.

```typescript
const data = user.toJSON();
// Returns: { id: 1, name: 'Alice', email: 'alice@example.com' }
```

## Automatic Features

**Timestamps:**
If `created_at` and `updated_at` columns exist, they're managed automatically.

```typescript
const post = new Record<Post>('posts', {
  title: 'Hello World',
  content: 'First post'
});

await post.Insert();
// created_at and updated_at automatically set

await post.Update({ title: 'Updated Title' }, { id: post.values.id });
// updated_at automatically updated
```

**Soft Deletes:**
If `deleted_at` column exists, Delete() performs soft delete automatically.

```typescript
await user.Delete({ id: user.values.id });
// Sets deleted_at to current timestamp instead of removing the row
```

## Common Patterns

**Fetch and modify:**
```typescript
const user = await usersTable.Record<User>({ where: { id: 1 } });

if (user) {
  await user.Update(
    { last_login: new Date() },
    { id: user.values.id }
  );
}
```

**API responses:**
```typescript
app.get('/users/:id', async (req, res) => {
  const user = await usersTable.Record<User>({
    where: { id: req.params.id }
  });
  
  if (!user) {
    return res.status(404).json({ error: 'Not found' });
  }
  
  res.json(user.toJSON());
});
```

**Bulk updates:**
```typescript
const users = await usersTable.Records<User>({
  where: { status: 'pending' }
});

for (const user of users) {
  await user.Update(
    { status: 'active', activated_at: new Date() },
    { id: user.values.id }
  );
}
```
