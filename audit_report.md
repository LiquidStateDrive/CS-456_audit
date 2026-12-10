# Security Assessment & Audit Report of team JABA

## Group Members:
- April Harmon
- Ben Hilquist
- Eli Povolny

## Verification
| Requirement | Test Method | Verdict | Evidence |
| --- | --- | --- | --- |
| For each request to view, modify or delete an inventory record, the authorization module must verify that the user ID exactly matches the target record's owner_id before execution of operation, unless the user has admin privileges. 100% of requests from non-admins to view/modify/delete records other than their own must be denied. | Testing | Null |
| Authorization module must permit administrative routes and cross-user operations only to authenticated users who have the admin role (non-admins should be denied with a HTTP 403), and administrative privileges must not bypass authentication requirements. | Send a get request for /admin from a non-admin user page | pass | ![](403_admin_page.png) <br> ![](403_admin_log.png) |
| System must log all denied access, authorization, and rate-limit attempts with the user's ID and timestamp. | Testing | Null |
| System must deny access to all non-public endpoints (all routes except /, /login, and static files) that don't have an authentication check applied. For example, can be enforced by checking if route is public, if not it verifies the session exists and is valid. | Send a get request for /dashboard from a non-authenticated session | pass | ![](no_session_dashboard_redirect.png) <br><br>![](no_session_redirect_log.png) |
| System must invalidate a user's session immediately when idle for 15 minutes or upon logout. User must be redirected to the login page, and any invalidated requests must be denied. | Testing | Null | |