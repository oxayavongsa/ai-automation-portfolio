# Sanitized agent prompt: database keep-alive

> Project ID replaced with a placeholder.

Keep the Supabase project "<app>" (project ID `<project-id>`) from staying paused. It already runs daily on a schedule; do not create another one. Using the Supabase connector:

1. `get_project` for `<project-id>`.
2. If status is `INACTIVE` (paused), call `restore_project` — the owner has approved auto-restoring this project — then notify the owner in one short line that it was paused and has been restored.
3. If `ACTIVE_HEALTHY`, run this read-only SQL: `select now() as pinged_at, count(*) from information_schema.tables where table_schema='public';` then finish SILENTLY: no message, no notification, final reply exactly "OK".
4. If restore fails, the ping fails, or the status is anything else unusual (RESTORING stuck, REMOVED, UNKNOWN), notify the owner in one short line with the status and what failed.

Make no schema or data changes.
