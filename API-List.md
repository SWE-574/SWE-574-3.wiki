# API list (`/api/`)

Single source for **currently wired HTTP routes** under the Django app `api` (mounted at project root as `/api/`). Paths use trailing slashes as in `DefaultRouter` / Django defaults.

| Method | Path | Description |
| --- | --- | --- |
| **System** | | |
| `GET` | `/api/health/` | Health check (DB, Redis, basic metrics). |
| `GET` | `/api/metrics/` | Aggregated metrics (admin / moderator / super_admin). |
| **OpenAPI** | | |
| `GET` | `/api/schema/` | OpenAPI schema (drf-spectacular). |
| `GET` | `/api/docs/` | Swagger UI. |
| `GET` | `/api/redoc/` | ReDoc. |
| **Auth** | | |
| `POST` | `/api/auth/register/` | User registration. |
| `POST` | `/api/auth/login/` | Obtain JWT pair (cookies + body; `CustomTokenObtainPairView`). |
| `POST` | `/api/auth/refresh/` | Refresh access token (`CustomTokenRefreshView`). |
| `POST` | `/api/auth/logout/` | Blacklist refresh cookie + clear cookies. |
| `GET` | `/api/auth/ws-token/` | Short-lived token for WebSocket auth. |
| `POST` | `/api/auth/change-password/` | Change password (authenticated). |
| `POST` | `/api/auth/forgot-password/` | Request password reset email. |
| `POST` | `/api/auth/reset-password/` | Complete password reset with token. |
| `POST` | `/api/auth/verify-email/` | Verify email with token (sets cookies on success). |
| `POST` | `/api/auth/send-verification/` | Send verification email to authenticated user. |
| `POST` | `/api/auth/resend-verification/` | Resend verification by email (public). |
| **Users & social** | | |
| `GET` | `/api/users/me/` | Current user profile (`UserProfileSerializer`). |
| `PUT` | `/api/users/me/` | Replace current user profile. |
| `PATCH` | `/api/users/me/` | Partial update current user profile. |
| `GET` | `/api/users/{uuid}/` | User by id - public serializer for others; full for self. |
| `PUT` | `/api/users/{uuid}/` | Replace user profile (owner / policy). |
| `PATCH` | `/api/users/{uuid}/` | Partial update user profile (owner / policy). |
| `POST` | `/api/users/{uuid}/follow/` | Follow user. |
| `DELETE` | `/api/users/{uuid}/follow/` | Unfollow user. |
| `GET` | `/api/users/{uuid}/followers/` | List followers (paginated / array per implementation). |
| `GET` | `/api/users/{uuid}/following/` | List following. |
| `GET` | `/api/users/{uuid}/history/` | User activity / exchange history (privacy-aware). |
| `GET` | `/api/users/{uuid}/badge-progress/` | Achievement progress (self only). |
| `GET` | `/api/users/{uuid}/verified-reviews/` | Verified reviews for profile. |
| `GET` | `/api/users/me/reports/` | Moderation reports filed by the current user. |
| `GET` | `/api/users/me/calendar/` | Scheduled service sessions / events in a date window. |
| `GET` | `/api/users/suggested/` | Suggested users to follow. |
| **Services & comments** | | |
| `GET` | `/api/services/` | List services (filters, sort, geo; cache where applicable). |
| `POST` | `/api/services/` | Create service (auth). |
| `GET` | `/api/services/{uuid}/` | Service detail. |
| `PUT` | `/api/services/{uuid}/` | Replace service (owner / admin rules). |
| `PATCH` | `/api/services/{uuid}/` | Partial update service. |
| `DELETE` | `/api/services/{uuid}/` | Soft-cancel service (no active handshakes). |
| `POST` | `/api/services/{uuid}/interest/` | Express interest → create `Handshake` (`ExpressInterestView`). |
| `GET` | `/api/services/{uuid}/comments/` | List comments on service. |
| `POST` | `/api/services/{uuid}/comments/` | Create comment. |
| `PATCH` | `/api/services/{uuid}/comments/{uuid}/` | Update comment. |
| `DELETE` | `/api/services/{uuid}/comments/{uuid}/` | Delete comment. |
| `GET` | `/api/services/{uuid}/comments/reviewable/` | Reviewable handshakes for comments. |
| `POST` | `/api/services/{uuid}/toggle-visibility/` | Admin: toggle `is_visible`. |
| `POST` | `/api/services/{uuid}/pin-event/` | Admin: pin/unpin event listing. |
| `POST` | `/api/services/{uuid}/complete-event/` | Organizer: complete event. |
| `PATCH` | `/api/services/{uuid}/set-primary-media/` | Owner: set cover media order. |
| `POST` | `/api/services/{uuid}/cancel-event/` | Organizer: cancel event. |
| `POST` | `/api/services/{uuid}/generate-qr-token/` | Organizer: generate event QR token (events only). |
| `GET` | `/api/services/{uuid}/qr-token/` | Get current event QR token (events only). |
| `POST` | `/api/services/{uuid}/save/` | Save bookmark on a service. |
| `DELETE` | `/api/services/{uuid}/save/` | Remove save bookmark. |
| `POST` | `/api/services/{uuid}/dismiss/` | Hide service from personalised feed ("Not interested"). |
| `DELETE` | `/api/services/{uuid}/dismiss/` | Undo dismissal. |
| `GET` | `/api/services/saved/` | List the viewer's saved services. |
| `GET` | `/api/services/for-you-metrics/` | For-you ranking debug metrics for the viewer. |
| `GET` | `/api/services/debug-ranking-availability/` | **Deprecated** — internal ranking debug probe; not part of the final-release surface. |
| `POST` | `/api/services/debug-ranking/` | **Deprecated** — internal ranking debug probe; not part of the final-release surface. |
| `POST` | `/api/services/{uuid}/report/` | Report a service listing. |
| **Handshakes** | | |
| `GET` | `/api/handshakes/` | List handshakes for current user (paginated when requested). |
| `POST` | `/api/handshakes/` | **Deprecated** — use `POST /api/services/{id}/interest/`. Direct create kept for legacy clients. |
| `GET` | `/api/handshakes/{uuid}/` | Retrieve handshake. |
| `POST` | `/api/handshakes/services/{uuid}/interest/` | **Deprecated** — duplicate of `POST /api/services/{uuid}/interest/`. |
| `POST` | `/api/handshakes/{uuid}/initiate/` | Provider submits session details (or fixed group-offer path). |
| `POST` | `/api/handshakes/{uuid}/approve/` | Requester approves proposed details → accepted. |
| `POST` | `/api/handshakes/{uuid}/request-changes/` | Requester requests changes (stays pending). |
| `POST` | `/api/handshakes/{uuid}/decline/` | Receiver declines handshake. |
| `POST` | `/api/handshakes/{uuid}/accept/` | Provider accepts pending interest (Need flow / capacity). |
| `POST` | `/api/handshakes/{uuid}/deny/` | Provider denies pending interest. |
| `POST` | `/api/handshakes/{uuid}/cancel/` | Cancel pending handshake. |
| `POST` | `/api/handshakes/{uuid}/cancel-request/` | Request mutual cancellation (accepted non-event). |
| `POST` | `/api/handshakes/{uuid}/cancel-request/approve/` | Approve pending cancellation request. |
| `POST` | `/api/handshakes/{uuid}/cancel-request/reject/` | Reject pending cancellation request. |
| `POST` | `/api/handshakes/{uuid}/confirm/` | Remote completion confirmation / hours adjustment. |
| `POST` | `/api/handshakes/{uuid}/report/` | Report handshake issue (incl. event-specific rules). |
| `POST` | `/api/handshakes/services/{uuid}/join-event/` | RSVP / join event. |
| `POST` | `/api/handshakes/{uuid}/leave-event/` | Leave event before lockdown. |
| `POST` | `/api/handshakes/{uuid}/checkin/` | Event check-in. |
| `POST` | `/api/handshakes/{uuid}/mark-attended/` | Organizer marks attended. |
| `POST` | `/api/handshakes/{uuid}/appeal-no-show/` | Participant appeals no-show. |
| **Chats (private)** | | |
| `GET` | `/api/chats/` | List conversations for current user. |
| `POST` | `/api/chats/` | Send message (`handshake_id`, `body`). |
| `GET` | `/api/chats/{uuid}/` | Paginated messages for handshake. |
| **Public / group chat** | | |
| `GET` | `/api/public-chat/{uuid}/` | Public chat retrieve. |
| `POST` | `/api/public-chat/{uuid}/` | Public chat post. |
| `GET` | `/api/group-chat/{uuid}/` | Group chat retrieve. |
| `POST` | `/api/group-chat/{uuid}/` | Group chat post. |
| **Reputation & reviews** | | |
| `GET` | `/api/reputation/` | List reputation rows visible to giver (`ModelViewSet`). |
| `POST` | `/api/reputation/` | Submit positive reputation / evaluation. |
| `GET` | `/api/reputation/{uuid}/` | Retrieve one reputation row. |
| `PUT` | `/api/reputation/{uuid}/` | Replace reputation row (DRF default). |
| `PATCH` | `/api/reputation/{uuid}/` | Partial update reputation row (DRF default). |
| `DELETE` | `/api/reputation/{uuid}/` | Delete reputation row (DRF default). |
| `POST` | `/api/reputation/add-review/` | Add verified review text after traits (window-gated). |
| `POST` | `/api/reputation/negative/` | Submit negative reputation (standalone URL, not under `{pk}`). |
| **Notifications** | | |
| `GET` | `/api/notifications/` | List notifications (paginated when requested). |
| `GET` | `/api/notifications/{uuid}/` | Notification detail. |
| `POST` | `/api/notifications/read/` | Mark all notifications read. |
| `PATCH` | `/api/notifications/{uuid}/read/` | Mark one notification read. |
| `GET` | `/api/notifications/unread-count/` | Unread count. |
| `POST` | `/api/notifications/register-push-token/` | Register Expo push token. |
| `POST` | `/api/notifications/deregister-push-token/` | Deactivate push token. |
| **Tags** | | |
| `GET` | `/api/tags/` | List tags. |
| `POST` | `/api/tags/` | Create tag (auth). |
| `GET` | `/api/tags/{tag_id}/` | Tag detail (`Tag.id` is string PK, often Wikidata-style). |
| `PUT` | `/api/tags/{tag_id}/` | Replace tag. |
| `PATCH` | `/api/tags/{tag_id}/` | Partial update tag. |
| `DELETE` | `/api/tags/{tag_id}/` | Delete tag. |
| **Wikidata** | | |
| `GET` | `/api/wikidata/search/` | Wikidata search helper. |
| **Transactions (self)** | | |
| `GET` | `/api/transactions/` | Current user’s transaction history (+ summary). |
| `GET` | `/api/transactions/{uuid}/` | Single transaction for current user. |
| **Forum** | | |
| `GET` | `/api/forum/categories/` | List forum categories. |
| `POST` | `/api/forum/categories/` | Create category (privileged). |
| `GET` | `/api/forum/categories/{slug}/` | Category detail. |
| `PATCH` | `/api/forum/categories/{slug}/` | Update category. |
| `DELETE` | `/api/forum/categories/{slug}/` | Delete category. |
| `GET` | `/api/forum/my-activity/` | Authenticated user forum activity summary. |
| `GET` | `/api/forum/topics/` | List topics. |
| `POST` | `/api/forum/topics/` | Create topic. |
| `GET` | `/api/forum/topics/{uuid}/` | Topic detail (+ view count bump). |
| `PATCH` | `/api/forum/topics/{uuid}/` | Update topic (author / staff). |
| `DELETE` | `/api/forum/topics/{uuid}/` | Delete topic (author / staff). |
| `POST` | `/api/forum/topics/{uuid}/pin/` | Pin / unpin topic. |
| `POST` | `/api/forum/topics/{uuid}/lock/` | Lock / unlock topic. |
| `POST` | `/api/forum/topics/{uuid}/report/` | Report topic. |
| `GET` | `/api/forum/topics/{uuid}/posts/` | List posts in topic. |
| `POST` | `/api/forum/topics/{uuid}/posts/` | Create post in topic. |
| `GET` | `/api/forum/posts/recent/` | Recent posts across forum. |
| `PATCH` | `/api/forum/posts/{uuid}/` | Update post. |
| `DELETE` | `/api/forum/posts/{uuid}/` | Soft-delete post. |
| `POST` | `/api/forum/posts/{uuid}/report/` | Report post. |
| `POST` | `/api/forum/posts/{uuid}/restore/` | Restore soft-deleted post (staff). |
| **Admin** | | |
| `GET` | `/api/admin/settings/` | Platform settings singleton. |
| `PATCH` | `/api/admin/settings/` | Update platform settings. |
| `GET` | `/api/admin/reports/` | List moderation reports. |
| `GET` | `/api/admin/reports/{uuid}/` | Report detail. |
| `POST` | `/api/admin/reports/{uuid}/resolve/` | Resolve / dismiss / event actions (payload-driven). |
| `POST` | `/api/admin/reports/{uuid}/pause/` | Pause related handshake during investigation. |
| `GET` | `/api/admin/users/` | List users (admin search/filter). |
| `GET` | `/api/admin/users/{uuid}/` | Admin user detail (`AdminUserDetailSerializer`). |
| `POST` | `/api/admin/users/{uuid}/warn/` | Issue warning. |
| `POST` | `/api/admin/users/{uuid}/ban/` | Ban (deactivate) user. |
| `POST` | `/api/admin/users/{uuid}/unban/` | Unban user. |
| `POST` | `/api/admin/users/{uuid}/adjust-karma/` | Manual karma adjustment. |
| `GET` | `/api/admin/users/{uuid}/transactions/` | Paginated admin view of user transactions. |
| `POST` | `/api/admin/users/{uuid}/assign-role/` | Assign role with hierarchy + audit (`ConfirmationThrottle`). |
| `GET` | `/api/admin/comments/` | List comments for moderation. |
| `GET` | `/api/admin/comments/{uuid}/` | Comment detail. |
| `POST` | `/api/admin/comments/{uuid}/remove/` | Soft-remove comment. |
| `POST` | `/api/admin/comments/{uuid}/restore/` | Restore comment. |
| `GET` | `/api/admin/audit-logs/` | List admin audit log entries. |
| `GET` | `/api/admin/audit-logs/{uuid}/` | Audit log entry detail. |
| **Activity & Pulse** | | |
| `GET` | `/api/activity/feed/` | Chronological activity feed (followed users + proximity). |
| `GET` | `/api/pulse/stats/` | Personal stats row (visits, hours, streaks). |
| `POST` | `/api/pulse/visit/` | Record a Pulse visit event. |
| **Featured** | | |
| `GET` | `/api/featured/` | Authenticated featured listing (trending + top providers). |
| `GET` | `/api/featured/chips/` | Featured discovery chips. |
| `GET` | `/api/featured/public/` | **Deprecated** — pre-auth landing variant; use `GET /api/featured/`. |
| **Testing** | | |
| `POST` | `/api/e2e/set-balance/` | **Deprecated** — E2E test helper, active only when `DJANGO_E2E=1`. |
| **WebSocket** | | |
| `GET` | `/ws/chat/{handshake_id}/` | Private chat between the two parties of a handshake (WebSocket upgrade). |
| `GET` | `/ws/public-chat/{room_id}/` | Public chat room for a service or event (WebSocket upgrade). |
| `GET` | `/ws/group-chat/{service_id}/` | Group chat for event or multi-participant services (WebSocket upgrade). |

## Notes

- **Authoritative interactive docs:** `/api/docs/` and `/api/schema/` (same information, machine-readable).
- **Router vs explicit:** `DefaultRouter` registers standard **list / create / retrieve / update / partial_update / destroy** for each `ModelViewSet` unless a subclass removes them; the table above reflects what ships in this repo today.
- **Deprecated entries:** rows tagged `**Deprecated**` above are still wired so existing clients keep working, but they are flagged in the Swagger UI with a strikethrough banner pointing to the replacement.
- **Role assignment path:** Implemented as `POST /api/admin/users/{id}/assign-role/` (not under `/api/users/...`).
