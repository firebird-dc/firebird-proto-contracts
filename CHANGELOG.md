# Changelog

## 1.0.0 (2026-12-29)

Breaking: the windowed-consent mode of maintenance events is removed. It
was never enabled in production, so no server ever sent these fields with a
meaningful value, and calling the removed RPC was always refused. REST
responses did carry the keys at their defaults (see Compatibility).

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

### Added

Maintenance event attachments on `MaintenanceEventService`:
`StartMaintenanceEventAttachmentUpload`,
`CompleteMaintenanceEventAttachmentUpload`,
`AbortMaintenanceEventAttachmentUpload`, `ListMaintenanceEventAttachments`
and `GetMaintenanceEventAttachment`, with their messages.

### Compatibility

- Binary protobuf (gRPC): compatible in both directions. Unknown fields are
  ignored, so a client and a server from different releases keep talking and
  the removed fields stay unset.
- REST requests: a client built from an older release still talks to the new
  server. The gateway ignores unknown JSON fields, so a request that still
  sets `AckMaintenanceEventRequest.window_version` is accepted and the value
  is ignored.
- REST responses: the keys of the removed fields are gone. The gateway emits
  unpopulated fields, so a server from before the removal returned them on
  every `MaintenanceEvent` at their defaults (for example
  `"windowVersion": 0`, `"workPeriods": []`, `"authRevision": "0"`,
  `"consentRevision": "0"`). The new server omits them. A consumer that
  checks for those keys sees the difference.
- REST responses from an older server, read with this release: a strict JSON
  decoder rejects the keys it no longer knows (Go `protojson.Unmarshal`
  returns `unknown field "windowVersion"`). Upgrade the server first, or
  decode with unknown fields ignored (Go
  `protojson.UnmarshalOptions{DiscardUnknown: true}`, Python
  `json_format.Parse(..., ignore_unknown_fields=True)`). The same applies to
  stored responses replayed later.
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
