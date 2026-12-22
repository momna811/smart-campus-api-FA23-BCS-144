# Smart Campus API — Fixes

## Bug 1: Application fails to start
- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the priority field in the schema.
- Fix: Added the comma so JavaScript can parse the model.

## Bug 2: Administrator authorization bypass
- File: src/middleware/auth.js
- Why it happened: The role check used assignment (=), making every authenticated user an administrator for the route.
- Fix: Used strict equality (===) to allow only the admin role and return 403 otherwise.

## Bug 3: Students can read other students' requests
- File: src/routes/requests.js
- Why it happened: GET /:id checked whether the request existed but did not check its owner.
- Fix: Reused isOwnerOrAdmin before returning the request; other students get 403.

## Bug 4: Request status can skip stages
- File: src/utils/workflow.js
- Why it happened: The transition rule accepted any later status rather than the next status only.
- Fix: Required next === current + 1 while retaining the invalid-status guard.

## Bug 5: Closed requests are counted as unresolved
- File: src/routes/requests.js
- Why it happened: The aggregation excluded Resolved but still included Closed.
- Fix: Matched only Submitted, Assigned and In Progress before grouping by category.

## Bug 6: Password hashes are returned to clients
- File: src/models/User.js
- Why it happened: User documents were serialized directly, including the stored password hash.
- Fix: Added a toJSON transform that removes password while retaining it internally for login.

## Bug 7: Invalid input and server errors expose internal details
- File: src/middleware/errorHandler.js
- Why it happened: MongoDB cast and validation errors fell through to 500, and all responses exposed error stacks.
- Fix: Mapped invalid inputs to 400, duplicate keys to 409, and returned only a safe message (generic for unexpected 500 errors).

## Warning 1: Duplicate email index
- File: src/models/User.js
- Why it happened: The email field already declared unique: true, but the same unique index was declared again.
- Fix: Removed the redundant schema.index call while preserving the unique email constraint.
