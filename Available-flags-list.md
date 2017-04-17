> Any entity can has more than one flag at the same time. If flags can't work for the same entity simultaneously they are listed in `Conflict` column.

## Available flags list

| Trait name | Logic | Database column | Flag type | Conflict |
| ---------- | ----- | ---------------- | --------- | -------- |
| `HasAcceptedAt` | Classic | `accepted_at` | Timestamp | `HasAcceptedFlag` |
| `HasAcceptedFlag` | Classic | `is_accepted` | Boolean | `HasAcceptedAt` |
| `HasActiveFlag` | Classic | `is_active` | Boolean | - |
| `HasApprovedAt` | Classic | `approved_at` | Timestamp | `HasApprovedFlag` |
| `HasApprovedFlag` | Classic | `is_approved` | Boolean | `HasApprovedAt` |
| `HasClosedAt` | Inverse | `closed_at` | Timestamp | `HasClosedFlag` |
| `HasClosedFlag` | Inverse | `is_closed` | Boolean | `HasClosedAt` |
| `HasExpiredAt` | Inverse | `expired_at` | Timestamp | `HasExpiredFlag` |
| `HasExpiredFlag` | Inverse | `is_expired` | Boolean | `HasExpiredAt` |
| `HasKeptFlag` | Classic | `is_kept` | Boolean | - |
| `HasPublishedAt` | Classic | `published_at` | Timestamp | `HasPublishedFlag` |
| `HasPublishedFlag` | Classic | `is_published` | Boolean | `HasPublishedAt` |
| `HasVerifiedAt` | Classic | `verified_at` | Timestamp | `HasVerifiedFlag` |
| `HasVerifiedFlag` | Classic | `is_verified` | Boolean | `HasVerifiedAt` |