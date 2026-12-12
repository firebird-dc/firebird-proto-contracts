# Changelog

## Unreleased: next major version

Breaking: the windowed-consent mode of maintenance events is removed. It
was never enabled in production, so no server ever sent these fields with a
value, and calling the removed RPC was always refused.

### Removed

RPC:

- `MaintenanceEventService.WithdrawMaintenanceEventAck`
  (`POST /api/v1/maintenance-events/{event_id}/withdraw-ack`)

Messages:

- `WithdrawMaintenanceEventAckRequest`
- `MaintenanceWorkPeriod`

Fields (numbers and names are now `reserved` and will never be reused):

- `AckMaintenanceEventRequest`: `window_version` (2)
- `MaintenanceEvent`:
  - `window_start_at` (30)
  - `window_end_at` (31)
  - `window_version` (32)
  - `work_scope_digest` (33)
  - `ack_requested_at` (34)
  - `ack_window_version` (35)
  - `consent_source` (36)
  - `consent_identity` (37)
  - `consent_decision` (38)
  - `work_started_at` (39)
  - `work_grant_id` (40)
  - `work_grant_state` (41)
  - `work_periods` (42)
  - `auth_revision` (43)
  - `auto_bypass_cancelled_for_version` (44)
  - `consent_revision` (45)

### Compatibility

- Wire: compatible. A client built from an older release still talks to the
  server. Protobuf and JSON parsers ignore unknown fields, so the removed
  fields simply stay unset. A request that still sets
  `AckMaintenanceEventRequest.window_version` is accepted and the value is
  ignored.
- REST: `POST /api/v1/maintenance-events/{event_id}/withdraw-ack` no longer
  exists and returns 404 (Not Found).
- Source: breaking for the generated SDKs. Go code that reads or sets the
  removed fields (`GetWindowVersion`, `WorkPeriods`, `ConsentRevision`, ...),
  uses `MaintenanceWorkPeriod` or `WithdrawMaintenanceEventAckRequest`, or
  calls `WithdrawMaintenanceEventAck` no longer compiles. Python code that
  touches these attributes fails at runtime. Remove those references; the
  rest of the maintenance-event contract (events, acknowledgement, the
  `DEADLINE` policy with `ack_deadline_at`, `BYPASSED` with `bypass_reason`)
  is unchanged.

Server side: firebird-api `chore(maintenance-events): remove the unused
windowed-consent mode`.
