# Usage

## Admin flow
1) Log in as an admin user.
2) Upload VM images (VHD/QCOW/QCOW2/VDI).
3) Create templates with CPU/RAM, OS type, idle timeout, and enable/disable state.
4) Manage users, templates, images, and running pods.
5) Monitor cluster resources from the Admin dashboard.

## User flow
1) Log in.
2) Start a lab from an enabled template.
3) Click **Connect** to open the SPICE console in a new tab.
4) End or delete labs when finished.

## Idle timeout behavior
- In the main UI, an inactivity prompt appears after the configured idle timeout.
- In the SPICE console tab, a similar prompt appears; if it reaches zero, the session is timed out and the VM is deleted.
- If you remain active, click **Yes, continue** to reset the timer.

## API usage
Authentication uses bearer tokens in `Authorization: Bearer <token>`.

Common endpoints:
- `POST /auth/login`
- `GET /user/templates`
- `POST /user/templates/{template_id}/start`
- `GET /user/pods`
- `POST /user/pods/{instance_id}/stop`
- `DELETE /user/pods/{instance_id}`
