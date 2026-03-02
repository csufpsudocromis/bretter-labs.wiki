# Usage

## Admin usage

### 1) Upload images

Admin -> Images:

- upload source VM disk
- monitor upload/finalize/import stages
- confirm image is ready for template use

### 2) Create templates

Admin -> Templates:

- choose image + OS type
- set CPU, RAM, idle timeout
- set pool min/max availability
- set enable/disable state

### 3) Runtime/storage tuning

Admin -> Settings (runtime/storage/appearance):

- tune clone storage class, runtime scheduling defaults, and UI branding

### 4) Observe health

Admin -> Resources / Alerts and Errors:

- inspect node/pod/storage pressure indicators
- review active alerts and rolling error logs

## User usage

### Start a lab

User -> Available Virtual Labs -> Start Lab.

Status transitions are surfaced in user UI (for example pending/building/starting/running).

### Connect

Connect button enables when lab is in running stage.

### Stop/delete

- stop preserves record state as stopped/completed
- delete removes runtime resources and record

## Idle behavior

- UI prompts user when inactivity exceeds configured threshold
- unattended sessions can be auto-stopped/deleted depending on template and runtime rules

## API endpoints (high-value)

Auth:

- `POST /auth/login`

User:

- `GET /user/templates`
- `POST /user/templates/{template_id}/start`
- `GET /user/pods`
- `POST /user/pods/{instance_id}/stop`
- `POST /user/pods/{instance_id}/start`
- `DELETE /user/pods/{instance_id}`

Admin (representative):

- users/templates/images/settings/resources/alerts-errors routes under `/admin/*`

## Access model

- bearer token auth for API calls
- admin routes require admin role

## Recommended operational pattern

- keep template catalog small and curated
- pre-stage warm pools for frequently launched templates
- monitor storage pressure and pending reasons during peak usage
