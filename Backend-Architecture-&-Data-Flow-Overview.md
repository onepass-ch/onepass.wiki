## Hierarchy

```text
User
 ├── Profile
 │     • Contains user display name, avatar, phone, country, and favorites.
 │
 ├── Pass (Universal Signed QR)
 │     • One per user — cryptographically signed by backend.
 │     • Fields: uid, kid, signature(uid, issuedAt, version).
 │     • Used for event entry verification.
 │     • Security: includes lastScannedAt for anti-replay and revokedAt for deactivation.
 │
 ├── Tickets → Linked to Events
 │     • Each ticket grants access to one Event.
 │     • Ownership: ownerId = User.uid, eventId = Event.eventId.
 │     • State: issued, listed, transferred, redeemed, revoked.
 │     • Pricing info: tierId, purchasePrice.
 │     • Concurrency: version (optimistic locking for updates).
 │     └── Listing (optional resale)
 │           • Created when a user lists their ticket for sale.
 │           • Contains sellerId, price, currency, status (active, sold, cancelled).
 │           • buyerId and completedAt recorded when sold.
 │           └── Transaction (payment record)
 │                 • Links payment details to the Listing.
 │                 • Fields: provider (e.g. "stripe"), providerTransactionId, amount, currency, status.
 │
 ├── Organizations (Organizer Role)
 │     • Represents a verified organizer or entity creating events.
 │     • Owned by a User; status can be pending, approved, or rejected.
 │     └── Events
 │           • Hosted by an Organization.
 │           • Fields: eventId, title, description, start/end time, venue (lat/lng/address).
 │           • Status: draft, published, closed, cancelled.
 │           • Region, images, tags, and pricingTiers for customization.
 │           • Tracks real-time stats: capacity, ticketsIssued, ticketsRedeemed.
 │
 ├── Validations (Scan History)
 │     • Each record = QR scan attempt at an event gate.
 │     • Fields: scanId, eventId, uid, ticketId?, validatorId?, deviceId?, timestamp, result.
 │     • Result values: ok, not_registered, replay, revoked.
 │
 ├── Notifications
 │     • Tracks communication events such as confirmations or reminders.
 │     • Fields: notificationId, userId, type, channel, sentAt, status.
 │
 ├── AuditLogs (Actions)
 │     • Immutable backend activity trail for all critical actions.
 │     • Fields: actorId, action, entityType, entityId, before, after, timestamp, ipAddress?.
 │     • Used for traceability, debugging, and compliance.
 │
 └── Key (System-Level Signer)
       • Represents public signing keys used for Pass generation.
       • Fields: kid, alg (Ed25519), publicKey, active, createdAt, expiresAt?, revokedAt?.
       • Only one key is active at a time; rotated periodically for security.
```

## Data Flow Summary

### 1. User Registration
- A new `User` and `Profile` are created.
- Backend generates a signed `Pass` (payload `{uid, issuedAt, version}`) using the active `Key`.

### 2. Event Creation (Organizer Flow)
- An organizer (User with an `Organization`) creates an `Event` with venue info, pricing tiers, and capacity.
- The event starts in `draft` and can be moved to `published` once complete.

### 3. Ticket Purchase / Registration
- When a user registers or purchases access to an event, a new `Ticket` is created.
- Ticket is linked to both `User` and `Event`.
- The backend increments `Event.ticketsIssued`.
- For payments, a `Transaction` is recorded (provider, amount, status).

### 4. Resale / Transfer
- A user can list a ticket by creating a `Listing`.
- Once sold:
  - A `Transaction` is created and linked.
  - The buyer becomes the new `Ticket.ownerId`.
  - The `Listing.status` changes to `sold`, and the ticket’s `transferLock` is cleared.

### 5. Event Check-In / QR Validation
- Scanner reads a user’s `Pass` QR code → `{uid, kid, signature, issuedAt, version}`.
- Backend verifies the signature using `Key.publicKey` associated with the `kid`.
- If signature is valid:
  - Check `Pass.lastScannedAt` for replay (reject if within short time window).
  - Find a `Ticket` for `{ownerId = uid, eventId}` in valid states (`issued`, `transferred`).
  - If found:
    - Create a `Validation { result = ok }`.
    - Update `Ticket.state = redeemed` and increment `Event.ticketsRedeemed`.
  - Else:
    - Create a `Validation { result = not_registered }`.
- Each scan appends an `AuditLog` entry.

### 6. Notifications
- For key actions (ticket confirmation, sale completion, event reminder), a `Notification` entry is created.
- Tracks delivery status to prevent duplicates.

### 7. Audit & Security
- Every data change (user action, ticket update, scan, etc.) is logged in `AuditLog`.
- Old records can be archived periodically.

### 8. Key Rotation
- New `Key` generated → marked `active = true`.
- Old key set to `active = false` and `expiresAt`.
- Backend uses new key for future `Pass` signing.
- Existing passes remain valid since scanners verify them using their `kid`.
