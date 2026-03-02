# API Reference

This page is the practical route map for the Bretter Labs backend API.

- Base backend routes are served by FastAPI.
- OpenAPI docs: `/docs`
- OpenAPI JSON: `/openapi.json`

## Auth and headers

- All endpoints except `POST /auth/login` and `GET /health` require a bearer token.
- Header format:

```http
Authorization: Bearer <token>
```

- Admin endpoints (`/admin/*`) also require admin role.

## Common response and error behavior

- Responses are JSON unless noted.
- Validation errors return `422`.
- Invalid/expired token returns `401`.
- Missing admin privilege returns `403`.
- Missing resources return `404`.
- State conflicts return `409`.
- Concurrency-limit blocks return `429`.

## System endpoint

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Liveness check (`{"status":"ok"}`) |

## Auth endpoint

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `POST` | `/auth/login` | `Credentials` (`username`, `password`) | `token` and `user` |

Example:

```bash
curl -sk https://<host>/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<password>"}'
```

## User endpoints (`/user/*`)

| Method | Path | Description | Returns |
| --- | --- | --- | --- |
| `GET` | `/user/templates` | List enabled templates | `VMTemplate[]` |
| `GET` | `/user/pods` | List caller instances with derived stage/detail | `VMInstance[]` |
| `POST` | `/user/templates/{template_id}/start` | Launch new instance from template | `VMInstance` |
| `POST` | `/user/pods/{instance_id}/stop` | Stop an instance | `VMInstance` |
| `POST` | `/user/pods/{instance_id}/start` | Restart an instance | `VMInstance` |
| `DELETE` | `/user/pods/{instance_id}` | Delete instance + pod + disk PVC | `204` |
| `POST` | `/user/pods/{instance_id}/activity` | Refresh activity heartbeat | `204` |
| `GET` | `/user/settings/site` | Read public site/theme settings | `SiteSettings` |
| `GET` | `/user/settings/sso` | Read public SSO settings | `SSOSettings` |

Notes:

- Start/restart require clone-ready images (`image.source_pvc` must exist).
- `VMInstance` includes `status_stage` and `status_detail` for richer UI feedback.

## Admin endpoints (`/admin/*`)

### Users

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `POST` | `/admin/users` | `UserCreate` | `UserOut` |
| `GET` | `/admin/users` | - | `UserOut[]` |
| `PATCH` | `/admin/users/{username}` | `UserUpdate` | `UserOut` |
| `DELETE` | `/admin/users/{username}` | - | `204` |

### Images

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `POST` | `/admin/images` | multipart file upload (`file`) | `ImageUploadTaskStatus` |
| `POST` | `/admin/images/direct-upload/start` | `DirectUploadStart` (`filename`, `size_bytes`) | `DirectUploadSession` |
| `GET` | `/admin/images/upload-tasks/{task_id}` | - | `ImageUploadTaskStatus` |
| `POST` | `/admin/images/import` | `ImageImport` | `ImageCreateResponse` |
| `GET` | `/admin/images` | - | `ImageMeta[]` |
| `PATCH` | `/admin/images/{image_id}` | `ImageRename` | `ImageMeta` |
| `DELETE` | `/admin/images/{image_id}` | - | `204` |

Upload task statuses:

- `uploading`
- `finalizing`
- `importing`
- `completed`
- `failed`

Direct upload handoff:

1. Call `POST /admin/images/direct-upload/start`.
2. Upload bytes to returned `upload_url` using `Authorization: Bearer <upload_token>`.
3. Poll `GET /admin/images/upload-tasks/{task_id}` until `completed` or `failed`.

### Templates

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `POST` | `/admin/templates` | `VMTemplateCreate` | `VMTemplate` |
| `GET` | `/admin/templates` | - | `VMTemplate[]` |
| `PATCH` | `/admin/templates/{template_id}` | `VMTemplateUpdate` | `VMTemplate` |
| `DELETE` | `/admin/templates/{template_id}` | - | `204` |

Warm-pool controls are part of template payload:

- `preclone_pool_size` (minimum ready clones)
- `preclone_pool_max` (autoscale ceiling)

### Cluster resources and operations

| Method | Path | Description | Returns |
| --- | --- | --- | --- |
| `GET` | `/admin/resources` | Cluster/node/storage overview + risk + recommendations | object |
| `GET` | `/admin/pods` | List all instances | `VMInstance[]` |
| `POST` | `/admin/pods/{instance_id}/stop` | Force stop instance | `VMInstance` |
| `DELETE` | `/admin/pods/{instance_id}` | Force delete instance | `204` |

### Alerts and errors

| Method | Path | Description | Returns |
| --- | --- | --- | --- |
| `GET` | `/admin/alerts-errors?page=1` | Alertmanager alerts + paged capped error log | `AlertsAndErrorsView` |
| `POST` | `/admin/alerts-errors/clear` | Truncate backend error log | `ErrorLogClearResult` |

### Settings

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `POST` | `/admin/settings/concurrency` | `ConcurrencySettings` | `ConcurrencySettings` |
| `POST` | `/admin/settings/idle-timeout` | `IdleTimeoutSettings` | `IdleTimeoutSettings` |
| `GET` | `/admin/settings/storage` | - | `StorageSettingsRead` |
| `PATCH` | `/admin/settings/storage` | `StorageSettingsUpdate` | `StorageSettingsRead` |
| `GET` | `/admin/settings/runtime` | - | `RuntimeSettingsRead` |
| `PATCH` | `/admin/settings/runtime` | `StorageSettingsUpdate` (compat path) | `RuntimeSettingsRead` |
| `GET` | `/admin/settings/site` | - | `SiteSettings` |
| `PATCH` | `/admin/settings/site` | `SiteSettings` | `SiteSettings` |
| `GET` | `/admin/settings/sso` | - | `SSOSettings` |
| `PATCH` | `/admin/settings/sso` | `SSOSettings` | `SSOSettings` |

## Core models used most often

- `VMTemplate`: template definition (CPU/RAM/image/network/pool controls).
- `VMInstance`: lab instance state, stage, detail, and console URL.
- `ImageUploadTaskStatus`: upload/finalize/import progress for image ingest.
- `StorageSettingsRead` and `RuntimeSettingsRead`: effective runtime values plus health/validation.

## Recommended integration pattern

1. Authenticate once with `/auth/login`.
2. Cache token and attach to all requests.
3. Use polling for long-running operations (`/user/pods`, upload tasks).
4. Treat `409`, `429`, and `507` as retry/operational conditions (not code defects).
