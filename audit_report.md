# Security Assessment & Audit Report of team JABA

## Group Members:
- April Harmon
- Ben Hilquist
- Eli Povolny

## Verification
| Requirement | Test Method | Verdict | Evidence |
| --- | --- | --- | --- |
| For each request to view, modify or delete an inventory record, the authorization module must verify that the user ID exactly matches the target record's owner_id before execution of operation, unless the user has admin privileges. 100% of requests from non-admins to view/modify/delete records other than their own must be denied. | Testing | Null |
| Authorization module must permit administrative routes and cross-user operations only to authenticated users who have the admin role (non-admins should be denied with a HTTP 403), and administrative privileges must not bypass authentication requirements. | Testing | Null |
| System must log all denied access, authorization, and rate-limit attempts with the user's ID and timestamp. | Testing | Null |
| System must invalidate a user's session immediately when idle for 15 minutes or upon logout. User must be redirected to the login page, and any invalidated requests must be denied. | Testing | Null |