# Security Assessment & Audit Report of team JABA

## Group Members:
- April Harmon
- Ben Hilquist
- Eli Povolny

## Verification
| Requirement | Test Method | Verdict | Evidence |
| --- | --- | --- | --- |
| Authorization module must permit administrative routes and cross-user operations only to authenticated users who have the admin role (non-admins should be denied with a HTTP 403), and administrative privileges must not bypass authentication requirements. | Send a get request for /admin from a non-admin user page | Pass | ![](403_admin_page.png) <br> ![](403_admin_log.png) |
| System must log all denied access, authorization, and rate-limit attempts with the user's ID and timestamp. | Tried to access the dashboard via the url http://localhost:8000/dashboard to trigger error log messages in the console. | Pass | ![](no_session_redirect_log.png) |
| System must deny access to all non-public endpoints (all routes except /, /login, and static files) that don't have an authentication check applied. For example, can be enforced by checking if route is public, if not it verifies the session exists and is valid. | Send a get request for /dashboard from a non-authenticated session | Pass | ![](no_session_dashboard_redirect.png) <br><br>![](no_session_redirect_log.png) |
| System must invalidate a user's session immediately when idle for 15 minutes or upon logout. User must be redirected to the login page, and any invalidated requests must be denied. | Logged in with admin, sent GET Request, waited 15 mins, then reloaded page which directed to a login page. | Pass | ![](inactive_logout.png) Logs showing timestamp 15 minutes apart and an unauthentication error message resulting in a 302 redirect to login. |

## Missed Threats
#### Unencrypted Network Packets
Due to the site using HTTP, any data sent over the network is in plan text.
#### Steps to reproduce
1. Start packet capture on a interface where the traffic is present
2. Wait for user to log in to website
3. Observe packet
![Wireshark Packet](packet_tcp.png)
The username and password is visible in the HTTP Form data.


