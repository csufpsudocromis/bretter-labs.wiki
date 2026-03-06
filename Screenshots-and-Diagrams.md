# Screenshots and Diagrams

This page provides quick visual context for architecture and runtime flows.

## Screenshots

These images are loaded from the repository `images/` folder.

![Bretter Labs screenshot 1 (thumbnail.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail.png)
![Bretter Labs screenshot 2 (thumbnail1.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail1.png)
![Bretter Labs screenshot 3 (thumbnail2.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail2.png)
![Bretter Labs screenshot 4 (thumbnail3.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail3.png)
![Bretter Labs screenshot 5 (thumbnail4.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail4.png)
![Bretter Labs screenshot 6 (thumbnail5.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail5.png)
![Bretter Labs screenshot 7 (thumbnail6.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail6.png)
![Bretter Labs screenshot 8 (thumbnail7.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail7.png)
![Bretter Labs screenshot 9 (thumbnail9.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail9.png)
![Bretter Labs screenshot 10 (thumbnail10.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail10.png)
![Bretter Labs screenshot 11 (thumbnail11.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail11.png)
![Bretter Labs screenshot 12 (thumbnail12.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail12.png)
![Bretter Labs screenshot 13 (thumbnail13.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail13.png)
![Bretter Labs screenshot 14 (thumbnail14.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail14.png)
![Bretter Labs screenshot 15 (thumbnail15.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail15.png)
![Bretter Labs screenshot 16 (thumbnail16.png)](https://raw.githubusercontent.com/csufpsudocromis/bretter-labs/main/images/thumbnail16.png)

## Architecture diagram

```mermaid
flowchart LR
  U["User Browser"] --> FE["Frontend React Vite"];
  A["Admin Browser"] --> FE;
  FE --> BE["Backend API FastAPI"];
  BE --> DB[("Postgres")];
  BE --> K8S["Kubernetes API"];
  K8S --> RP["Runner Pods QEMU SPICE websockify"];
  K8S --> PVC["PVCs and DataVolumes"];
  K8S --> JOBS["Finalize and Import Jobs"];
  RP --> CONS["Browser Console NodePort"];
  CONS --> U;
```

## VM launch lifecycle

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Building: pod creating / image pull / volume attach
  Pending --> Starting: pod running, not ready
  Building --> Starting
  Starting --> Running: container ready
  Running --> Stopped: user/admin stop
  Running --> Failed: runtime failure
  Running --> Completed: process exits cleanly
  Stopped --> Pending: restart
  Completed --> [*]
  Failed --> [*]
```

## Image upload and finalize flow

```mermaid
sequenceDiagram
  participant UI as Admin UI
  participant API as Backend API
  participant CDI as CDI UploadProxy/DataVolume
  participant JOB as Finalize/Import Jobs
  participant PVC as Source PVC

  UI->>API: POST /admin/images/direct-upload/start
  API-->>UI: upload_url + upload_token + task_id
  UI->>CDI: POST image bytes (Bearer upload_token)
  UI->>API: GET /admin/images/upload-tasks/{task_id}
  API->>JOB: finalize job (format/checksum)
  JOB->>PVC: create/fill clone source PVC
  API-->>UI: task status importing/completed
```

## Warm pool refill flow

```mermaid
flowchart TD
  A[Template preclone min/max] --> B[Warm pool controller loop]
  B --> C{Ready clones < target?}
  C -- yes --> D[Create clone PVCs]
  C -- no --> E[No action]
  D --> F[Ready PVC inventory]
  F --> G[Start-lab reserves warm PVC]
```

Related pages:

- [Architecture](Architecture)
- [VM Lifecycle and Status](VM-Lifecycle-and-Status)
- [Storage and Image Pipeline](Storage-and-Image-Pipeline)
