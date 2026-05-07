# Software Requirements Specification (SRS)
## Core Modules: Authentication, User Profile, Admin Panel, Forum

---

# 1. Login / Authentication

## 1.1 Purpose
Provide secure access control, session management, and role-based authorization for users and administrators.

## 1.2 Actors
- **Visitor (Unauthenticated)**
- **User (Authenticated)**
- **Admin (Authenticated + Admin Role)**

## 1.3 Permissions Overview

| Role      | Login | Access Profile | Create Forum Content | Access Admin Panel |
|-----------|-------|---------------|----------------------|---------------------|
| Visitor   | Yes    | No            | No                   | No                  |
| User      | Yes    | Yes            | Yes                   | No                  |
| Admin     | Yes    | Yes            | Yes                   | Yes                  |

---

## 1.4 Functional Requirements

### FR-AUTH-01 - Login
- Users shall log in using **email/username + password**.
- On success:
  - Create authenticated session (cookie/JWT).
  - Redirect to intended page or default landing page.
- On failure:
  - Show generic error message ("Invalid credentials").

### FR-AUTH-02 - Logout
- Users shall be able to log out.
- System shall invalidate session.
- User shall be redirected to a public page.

### FR-AUTH-03 - Registration (If Enabled)
- Users shall register with unique email/username.
- Password must meet defined security rules.
- Duplicate accounts shall be prevented.

### FR-AUTH-04 - Session Management
- Sessions shall persist across refresh.
- Expired sessions shall require re-login.

### FR-AUTH-05 - Route Protection
- Protected routes require authentication.
- Admin routes require admin role.
- Unauthorized access:
  - Unauthenticated → Redirect to Login.
  - Unauthorized role → Show 403 error page.

### FR-AUTH-06 - Password Reset (Optional)
- Users shall reset password via email token.
- Reset tokens shall expire after defined time.

---

## 1.5 User Flows

### Login Flow
1. User enters credentials.
2. System validates.
3. If valid → session created → redirect.
4. If invalid → show error.

### Protected Route Flow
1. User attempts protected route.
2. System checks authentication.
3. If not authenticated → redirect to Login.
4. After login → return to original page.

---

## 1.6 Edge Cases

- Multiple failed login attempts → rate limiting.
- Expired session during use → force re-login.
- Network error → show retry option.
- Suspended account → block access with message.

---

# 2. User Profile

## 2.1 Purpose
Allow users to view and manage their personal information and participation data.

## 2.2 Actors
- User (Own Profile)
- Other Users (Public View)
- Admin

---

## 2.3 Functional Requirements

### FR-PRO-01 - View Own Profile
System shall display:
- Username
- Avatar
- Join date
- Bio (if available)
- Forum statistics (optional)

### FR-PRO-02 - Edit Profile
Users shall edit:
- Display name
- Bio
- Avatar
- Contact preferences (if supported)

System shall:
- Validate inputs.
- Persist updates.
- Show confirmation message.

### FR-PRO-03 - Public Profile View
Other users may view public profile fields only.
Sensitive fields (email, roles) shall not be shown.

### FR-PRO-04 - Account Status Display
Profile shall indicate:
- Account status (active/suspended)
- Role badge (if applicable)

---

## 2.4 Permissions

| Action                  | User (Self) | Other User | Admin |
|--------------------------|-------------|------------|--------|
| View profile            | Yes          | Public only| Yes     |
| Edit profile            | Yes (self)   | No         | Limited |
| Change role/status      | No          | No         | Yes     |

---

## 2.5 Edge Cases
- Avatar upload failure → keep old avatar.
- Invalid input → highlight field.
- Suspended account → restrict posting actions.

---

# 3. Admin Panel (Backoffice)

## 3.1 Purpose
Provide administrative tools for user and content management.

## 3.2 Access Control
- Only users with `admin` role may access.
- Non-admin → 403 Unauthorized.

---

## 3.3 Functional Requirements

### FR-ADM-01 - Dashboard
Admin dashboard shall display:
- Total users
- Active users
- Forum posts count
- Flagged reports count

### FR-ADM-02 - User Management
Admin shall:
- Search users.
- View full user profile.
- Change account status (active/suspended).
- Assign roles (if enabled).

Destructive actions require confirmation.

### FR-ADM-03 - Content Moderation
Admin shall:
- View posts and comments.
- Filter by status (active/flagged/removed).
- Remove or restore content.
- Lock posts (optional).

### FR-ADM-04 - Reports Management
System shall:
- Maintain reports queue.
- Allow admin to dismiss or take action.
- Log moderation decision.

### FR-ADM-05 - Audit Log
System shall record:
- Admin ID
- Action type
- Target entity
- Timestamp
- Optional reason

---

## 3.4 Edge Cases
- Prevent removal of last admin.
- Content deleted while reviewing → show "Content unavailable".
- Stale permissions → require re-authentication.

---

# 4. Forum / Community Module

## 4.1 Purpose
Enable structured discussions, content creation, and moderated interactions.

## 4.2 Actors
- Visitor (Read-only if public)
- User (Create & interact)
- Admin (Moderation)

---

## 4.3 Functional Requirements

### FR-FOR-01 - Browse Posts
System shall allow:
- Viewing posts list.
- Filtering by category.
- Sorting (newest, most active).

### FR-FOR-02 - View Post
System shall display:
- Title
- Body
- Author
- Timestamp
- Comments
- Reaction count (optional)

### FR-FOR-03 - Create Post
Authenticated users shall:
- Create posts with title and body.
- Select category (if required).
- Submit validated content.

### FR-FOR-04 - Comment
Authenticated users shall:
- Add comments to posts.
- Edit/delete own comments (policy-based).

### FR-FOR-05 - Edit/Delete Own Content
Users may:
- Edit own posts/comments.
- Soft delete content (if enabled).

### FR-FOR-06 - Report Content
Users may:
- Report posts/comments.
- Select reason.
- Submit optional explanation.

### FR-FOR-07 - Moderation Actions
Admins may:
- Remove posts/comments.
- Lock threads.
- Pin posts.

---

## 4.4 Permissions

| Action                | Visitor | User | Admin |
|-----------------------|---------|------|--------|
| View posts            | Yes      | Yes   | Yes     |
| Create post           | No      | Yes   | Yes     |
| Comment               | No      | Yes   | Yes     |
| Edit own content      | No      | Yes   | Yes     |
| Moderate content      | No      | No   | Yes     |

---

## 4.5 Edge Cases
- Deleted user → content shows "Deleted User".
- Locked thread → comment input disabled.
- Spam behavior → rate limiting.
- Network failure → retry mechanism.

---

# 5. Cross-Cutting Requirements

## 5.1 UI States
All modules shall support:
- Loading state
- Empty state
- Error state
- Success confirmation (toast/message)

## 5.2 Security
- Passwords hashed securely.
- Secure session storage.
- Role-based access enforcement on backend.

## 5.3 Logging
- Authentication attempts logged.
- Admin actions audited.
- Moderation actions traceable.