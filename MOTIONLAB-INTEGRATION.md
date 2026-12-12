# MotionLab consumer integration (functional alpha 0.1)

This is an opt-in integration contract for a separate, local motion-analysis service. It is not an instruction to replace an existing engine, alter current workflows, or add a mandatory dependency without an explicit implementation task.

## Launch and connect (Windows)

Use a separately installed, trusted MotionLab checkout. Store its root as a user-configurable local setting; do not hard-code a developer's filesystem paths or assume that repositories are siblings. The installation must already have its DirectML research environment and required model assets. API setup installs only HTTP/decoder packages, not models.

For an application-managed child process, use the executable `<MotionLab root>/research/.work/envs/probe-directml/Scripts/python.exe`, with working directory set to the MotionLab root. Set these environment variables on the child (not globally):

- `PYTHONDONTWRITEBYTECODE=1`
- `MOTIONLAB_DIS_PROFILE=baseline`
- `MOTIONLAB_DML_FALLBACK_DIAGNOSTIC=0`

Run `-m motionlab_api.setup` as a separate setup process when provisioning or updating the API runtime; check its exit code. Then spawn the same executable with arguments `-m motionlab_api --port 0` (no shell, capture stdout and stderr separately). The interactive `Launch MotionLab API.bat` is for manual diagnostics and can pause on failure; prefer the direct child process for automated startup. Do not modify the installed engine environment or clone/download private assets automatically.

Read the first JSON startup record on stdout. Its fields are `port`, `api_version`, `engine_profile`, and `token`. The port is selected at runtime; there is no fixed port or permanent token. The service binds to IPv4 loopback only. Construct the origin as `http://127.0.0.1:<port>`. Every request requires `Authorization: Bearer <token>`, including health and OpenAPI. Send JSON bodies with `Content-Type: application/json`. Keep the token in process memory; redact it from logs and never commit it. Consume stderr asynchronously so the process cannot block on a full pipe.

After receiving the handshake, retry authenticated GET `/v1/health` with a bounded startup deadline until `process == "ready"`; check API version and report incompatible versions explicitly. The inference runtime may initialize lazily on the first analysis. Query GET `/v1/capabilities` and GET `/v1/resources` to discover supported relationships, measurements, transformations and limits. Handle process exit and startup failure without blocking the UI.

An independently launched service may also be used if explicitly configured with its current port and token. A consumer must not shut down a service it does not own. For an owned process, close sessions, POST `/v1/shutdown`, await termination with a bounded grace period, and only force-stop its own child if necessary. The service currently defaults to a persistent local cache; if running multiple independent service instances, use distinct `--cache-dir` paths to avoid concurrent access to the same cache. Avoid concurrent GPU validation or heavy perception sessions.


The scene identity registry is now the default API engine (profile `motionlab-identity-registry-exp-10`). Use `--legacy` to explicitly launch the original `motionlab-consolidated-1` engine. The existing `--identity-registry` flag remains supported as an explicit selection of the default. The registry was externally validated on constructed 720p30 transport at 6 and 30 Hz; natural-motion accuracy remains under evaluation. The experimental profile uses approximately five pose refreshes per second (v10) and a four-second candidate identity-link horizon, derived from median decoded sample spacing. It consolidates scene-local identities retrospectively, preserves raw evidence under `raw_evidence` in observations, and may use the independent person detector even with object tracking disabled. Scene observations are spooled to temporary SQLite storage with no fixed scene-frame or tracklet ceiling; identity resolution and projection retain the actual scene boundary. Existing decoder/cache/disk and interpretation request capacity limits still apply. Cache compatibility is profile-specific. Use only after the active research test finishes.


For the registry profile, `/v1/capabilities` advertises disk-backed scene storage and the absence of fixed scene ceilings, and all profiles advertise `max_result_samples`. `/geometry` includes `identity_revision`, `identity_discontinuities`, per-entity `identity_status` and `identity_evidence_id`; the first geometry frame of each scene and scene metadata expose identity summary counts. These are diagnostics, not calibrated identity certainty. Keep canonical IDs for selection and display; raw evidence IDs are provenance only. Never infer a motion derivative across an identity discontinuity. Provisional observations remain in `/observations` rather than becoming selectable targets.

## Compatibility policy — required for every consumer

The API contract version and engine profile are separate. The current API version is `0.1`; `engine_profile` identifies the perception implementation and cache compatibility, not the API contract. The current registry profile is `motionlab-identity-registry-exp-10` **for information only** and will change during development.

- Never require an exact engine profile string, a particular `exp-N` suffix, or a minimum numerical profile revision. Remove existing checks requiring `motionlab-identity-registry-exp-4`; do not merely replace the literal with v10.
- Check the API version against versions actually supported by the consumer (currently `0.1`), then query authenticated `GET /v1/capabilities`. If canonical person identity/geometry is required, require `identity_registry.geometry_identity_metadata == true`. If persistent scene inventory is required, check `scene_presence` and supported states/schema. If anatomical plausibility metadata is required, check `motion_plausibility` and supported revision. Check requested relationships, measurements, transformations and limits against capabilities.
- Accept any engine profile, including unfamiliar future profiles, whose actual API version, capabilities and response schemas satisfy the workflow. Reject unsupported contract versions or missing required capabilities with a diagnostic naming the actual incompatibility. Do not tell the user to update merely because the profile differs from an example.
- Verify that startup, health and capabilities describe the same running service. This is a consistency check, not an engine revision pin. Record the actual profile for diagnostics and include it in consumer-owned persisted analysis/cache compatibility keys along with source identity, analysis options and relevant contract/schema versions. Never reuse incompatible evidence or spoof a profile. Restart owned services and reanalyze after an engine update; IDs are scoped to their analysis and scene.
- Launch with normal default arguments (no profile flag). Use `--legacy` only for an explicitly requested compatible legacy workflow. `--identity-registry` remains accepted.

Illustrative startup logic:
```text
health = authenticated GET /v1/health
caps = authenticated GET /v1/capabilities
require health.process == "ready"
require health.api_version is in supported_api_versions
require caps.api_version == health.api_version
require caps.engine_profile == health.engine_profile
if workflow_requires_canonical_identity:
    require caps.identity_registry.geometry_identity_metadata == true
if workflow_requires_presence:
    require supported scene_presence states and schema
require requested features are present in caps
log actual engine_profile
# No fixed engine profile or exp-N comparison.
```
Validate actual response schemas at the application boundary. Features not required by the workflow need not be mandatory.

## Discovery and documentation

GET `/openapi.json` with the bearer header retrieves the live OpenAPI definition. Fetch it through the application/HTTP client; the default Swagger UI routes are also behind authentication, and ordinary browser navigation or Swagger's schema request may return 401 because middleware authentication is not represented as an OpenAPI security scheme. OpenAPI currently describes routes and parameters but many request bodies and responses are generic JSON dictionaries; it is not a complete typed data contract. Inspect capabilities, actual responses and the provider's documentation rather than assuming generated types are comprehensive.

## Minimal end-to-end flow

Paths below are relative to the origin, not to an additional /v1 prefix.

1. POST `/v1/sessions` with `{"video":"D:/videos/example.mp4"}`. Retain returned `id` as sid. The source must be a readable local video path, not an upload or network URL.
2. POST `/v1/sessions/{sid}/analyses` with `{"options":{"sample_hz":6,"enable_objects":false}}`. Retain `analysis_id` and `job_id`. Optional `start_s`, `end_s` and `force` (top level, bypass cache) are supported. Default sampling is 6 Hz, permitted 1–30 Hz, no upsampling.
3. Poll GET `/v1/jobs/{job_id}` asynchronously. States: queued, running, cancel_requested, succeeded, failed, cancelled. Use stage, processed and total (may be null) for progress; handle error details and allow cancellation via POST `/v1/jobs/{job_id}/cancel`. Proceed only on succeeded.
4. GET `/v1/analyses/{aid}`, `/scenes`, `/focals` and `/geometry?cursor=-1&limit=200` (append suffixes to /v1/analyses/{aid}). Use `next_cursor` until null; page limit up to 1000. Raw evidence is at `/observations`. Geometry is already mapped to source-image pixels and includes source dimensions, time_s, source_frame, scene_id, entities with box/center/points, and explicit connections with source_id, target_id, source_xy, target_xy, vector, status and confidence. Preserve missing values, confidence, timestamps and scene boundaries. Do not multiply the geometry by the analysis scale again.
5. Present the engine-proposed target, region and point candidates; selection is not arbitrary ROI drawing. GET `/v1/sessions/{sid}/selection`; PUT the same route with `{"expected_revision":<current revision>,"focal_ids":[<returned IDs>],"weights":{}}`. Empty focal selection uses automatic selection. Weights are optional 0–100 priorities keyed by returned focal IDs. A new active analysis resets selection and corrections; reread current revisions.
6. POST `/v1/sessions/{sid}/results` with e.g. `{"layer":"interpreted","scope":{"start_s":0,"end_s":20},"measurements":["distance","relative_velocity","projected_angle"],"relationships":["intra_person","person_person"]}`. Poll the returned job_id. GET `/v1/results/{result_id}` for series, general_confidence and coverage; GET `/v1/results/{result_id}/samples?cursor=0&limit=200` for paged samples until next_cursor is null. IDs are scoped to their analysis and scene. Use returned units and reference semantics; do not equate projected image angles with physical orientation.
7. For visualization, optionally GET `/v1/sessions/{sid}/frame?source_frame=<index>` (JPEG bytes, not JSON; X-Source-Frame, X-Source-Time-S, X-Source-Width and X-Source-Height headers). Alternatively render the same local video and synchronize using source timestamps/frame numbers.
8. DELETE results when no longer needed; DELETE `/v1/sessions/{sid}` when done. Cached perception can be reused for compatible sources and options. Selection, corrections and interpretations are session-scoped, not persistent preferences.

GET/PUT `/v1/sessions/{sid}/corrections` supports revision-checked non-destructive exclusion of source-frame indices, intervals and eligible same-scene non-overlapping target aliases. Use the provider documentation before exposing these controls. A 409 revision conflict requires refetching and reconciling controls, not blindly retrying. Handle 400 invalid input, 401 unauthorized, 404 missing, 409 conflict and 429 capacity; preserve job failures separately from HTTP errors.

## Consumer requirements

- Keep transport/process lifecycle separate from the UI. For desktop web-based shells, hold the token and child process in the privileged backend/main process; expose narrow typed IPC to the renderer. Do not expose the server to the network or assume browser CORS support.
- Keep observed geometry, interpreted series and consumer-generated/transformed output distinct. Confidence is heuristic evidence quality (0–1), not calibrated accuracy. Missing values are not zero motion. Preserve time and units; do not invent missing evidence, bridge scene cuts or infer physical 3D/depth/facing.
- Current relationship vocabulary includes intra_person, person_person, person_environment and optional person_object. Object tracking is disabled by default; environment-reference measurements are limited to supported residual velocities. Query capabilities for current availability and limits. Narrow large interpretation requests instead of truncating silently.
- The consumer owns rendering and downstream use. Do not access the provider's model internals, SQLite cache schema or private Python modules beyond the documented startup entry point. Report missing API capabilities to the MotionLab project rather than silently implementing substitute perception.
- Start with a small end-to-end acceptance workflow: owned startup, authenticated health/capabilities, local video analysis, progress/cancel, source-aligned overlay with focal targets and connections, selectable focal IDs, interpreted series and confidence, cleanup, cache reuse. Validate actual process launch and real natural video; do not claim integration success until exercised locally.

This is an alpha contract. It does not establish production readiness or independent natural-scene tracking accuracy.

## Repository-specific guidance

Any future MotionLab adapter should remain optional and independent of the existing inference and bundle path. A separately supplied MotionLab installation and its local documentation are prerequisites; this public repository does not distribute or identify private source locations. Do not replace the existing workflow or bundle contract merely because this document exists.

Provider references are in the supplied MotionLab checkout: `motionlab_api/README.md` and `MotionLab-Functional-API-Spec.md`.
