# TuftForge Security Specification

## Data Invariants
1. A user profile must match the `request.auth.uid`.
2. An order must belong to a valid `userId`.
3. Orders have immutable `userId` and `createdAt` fields once created.
4. Terminal states like `shipped` should ideally lock the order (though admins might need to update).

## The Dirty Dozen Payloads (Rejection Tests)
1. **Identity Spoofing**: Attempting to create an order for `userId: 'someone_else_uid'`.
2. **Shadow Field Injection**: Adding `isAdmin: true` to a User document.
3. **Invalid ID**: Document IDs that are 2KB long.
4. **Invalid Type**: Setting `pileHeight` to `super-long` (not in enum).
5. **PII Leak**: Authenticated user trying to `get` another user's profile.
6. **Self-Promotion**: User trying to change their own profile `createdAt`.
7. **Query Scraping**: Authenticated user trying to `list` all orders without a `userId` filter.
8. **State Shortcut**: User trying to update status from `pending` to `shipped`.
9. **Zero-Byte Resource**: Creating an order with a massive 5MB string description (boundary check).
10. **Orphaned Order**: Creating an order with a `userId` that doesn't exist in `/users/` (though Firebase allows it, we should check if possible).
11. **Negative Price**: Submitting an order with `price: -100`.
12. **Future Timestamp**: Setting `createdAt` to a year from now.

## Test Runner (Conceptual)
`firestore.rules.test.ts` would verify these rejections using the Firebase Emulators.
