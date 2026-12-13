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


The default API engine is the revised scene identity registry with independent gross-motion evidence and body-only anatomical evidence gating (profile `motionlab-identity-registry-exp-12`). Use `--previous-engine` for the preceding v11 gross-motion registry, `--registry-v10` for historical v10, or `--legacy` for the original `motionlab-consolidated-1` engine. v11 passed external API acceptance; v12 passed 64 research runs and 16 regression checks. v12 external API acceptance passed (six analysis runs and five launch configurations). The existing `--identity-registry` flag remains supported as an explicit selection of the default. The registry was externally validated on constructed 720p30 transport at 6 and 30 Hz; natural-motion accuracy remains under evaluation. The experimental profile uses approximately five pose refreshes per second (v10) and a four-second candidate identity-link horizon, derived from median decoded sample spacing. It consolidates scene-local identities retrospectively, preserves raw evidence under `raw_evidence` in observations, and may use the independent person detector even with object tracking disabled. Scene observations are spooled to temporary SQLite storage with no fixed scene-frame or tracklet ceiling; identity resolution and projection retain the actual scene boundary. Existing decoder/cache/disk and interpretation request capacity limits still apply. Cache compatibility is profile-specific. Use only after the active research test finishes.


For the registry profile, `/v1/capabilities` advertises disk-backed scene storage and the absence of fixed scene ceilings, and all profiles advertise `max_result_samples`. `/geometry` includes `identity_revision`, `identity_discontinuities`, per-entity `identity_status` and `identity_evidence_id`; the first geometry frame of each scene and scene metadata expose identity summary counts. These are diagnostics, not calibrated identity certainty. Keep canonical IDs for selection and display; raw evidence IDs are provenance only. Never infer a motion derivative across an identity discontinuity. Provisional observations remain in `/observations` rather than becoming selectable targets.

## Compatibility policy — required for every consumer

The API contract version and engine profile are separate. The current API version is `0.1`; `engine_profile` identifies the perception implementation and cache compatibility, not the API contract. The current default profile is `motionlab-identity-registry-exp-12` **for information only** and will change during development.

- Never require an exact engine profile string, a particular `exp-N` suffix, or a minimum numerical profile revision. Remove existing checks requiring `motionlab-identity-registry-exp-4`; do not merely replace the literal with v10.
- Check the API version against versions actually supported by the consumer (currently `0.1`), then query authenticated `GET /v1/capabilities`. If canonical person identity/geometry is required, require `identity_registry.geometry_identity_metadata == true`. If persistent scene inventory is required, check `scene_presence` and supported states/schema. If anatomical plausibility metadata is required, check `motion_plausibility` and supported revision. Check requested relationships, measurements, transformations and limits against capabilities.
- Accept any engine profile, including unfamiliar future profiles, whose actual API version, capabilities and response schemas satisfy the workflow. Reject unsupported contract versions or missing required capabilities with a diagnostic naming the actual incompatibility. Do not tell the user to update merely because the profile differs from an example.
- Verify that startup, health and capabilities describe the same running service. This is a consistency check, not an engine revision pin. Record the actual profile for diagnostics and include it in consumer-owned persisted analysis/cache compatibility keys along with source identity, analysis options and relevant contract/schema versions. Never reuse incompatible evidence or spoof a profile. Restart owned services and reanalyze after an engine update; IDs are scoped to their analysis and scene.
- Launch with normal default arguments (no profile flag). Use `--previous-engine` only for an explicitly requested compatible preceding-default workflow, `--registry-v10` for historical v10, or `--legacy` for the original engine. `--identity-registry` remains accepted.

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

## Understanding MotionLab output — consumer reference

### Data hierarchy and continuity

| Term | Meaning and consumer treatment |
|---|---|
| Session | Local workspace with an active analysis and independently revisioned selection/corrections. Not a media identity. |
| Analysis | Immutable sampled perception of a source interval under a particular engine and options. Scope every target key by analysis ID and scene ID. |
| Scene | Detector-estimated camera/visual continuity, not a semantic activity or person count. Read `/scenes`; `id`, `start_frame` (analysis sample ordinal), `start_s`, `end_frame_exclusive`, `end_s`, `reason`; final scene marks `last_sample_inclusive` because end_s is its last sample. Respect actual returned boundaries; do not assume scene IDs are globally unique. Cuts may be missed or falsely detected. |
| Frame/sample | `time_s` is source presentation time; `source_frame` is zero-based source ordinal, not analysis index. Sampling is 1–30 Hz (default 6), no upsampling. Derivatives use elapsed seconds, not nominal frame rate. |
| Entity / target | Scene-local canonical tracked entity: `role=person` or `role=target` (optional non-person object). The term target also denotes a selectable focal type. IDs are opaque and not real-world person identity. A box can be supported with incomplete anatomy. |
| Point | Named anatomical landmark belonging to a person, or other engine-returned point. Public point ID is entity ID + "/" + local point name. Discover supported names/edges in capabilities. A known point name does not imply known coordinates. |
| Region | Focal candidate based on an entity box or union of a co-observed pair's boxes. Preview is not segmentation or a live ROI. |
| Connection / relationship | Directed association between existing endpoints, with explicit type, vector and validity. A connection is not proof of physical contact or interaction intent. |
| Result series | Measurement for a particular scene, relationship, directed endpoints and reference frame. Read series descriptors before interpreting paged samples. |
| Result interval | Derived summary of contiguous measurements (e.g. range or periodicity), not a scene or a semantic motion event. |

Scenes are not subdivided merely because a person is briefly obscured, a target enters/leaves, or relative movement changes. Do not create scene breaks at processing chunks, pagination or changes in selected targets. An identity discontinuity is a motion barrier for that entity even within the same scene. Consumers may group evidence for their own use, but must preserve original scene boundaries and distinguish their own annotations.

### Target identity, presence and geometry are separate

Use `/geometry` for canonical spatial evidence and `/observations` for diagnostic/perception evidence (analysis raster). Under the identity registry capability, `identity_status=established` is admission based on engine evidence, not verified identity. `identity_evidence_id` identifies underlying raw track evidence; it can change even when canonical ID stays stable. `identity_discontinuities` lists IDs whose derivatives must reset. `raw_evidence.entities` and `raw_evidence.relationships` preserve provisional and original evidence, not additional canonical people; do not render both layers as distinct targets. `identity_registry` maps raw IDs to canonical IDs with status. Never use array position, color, left/right location or raw ID as person identity. Do not infer cross-scene or cross-analysis identity.

When `scene_presence` is supported, read `scene_presence.entities` as persistent scene-local person inventory (from first establishment, not proof of total people in the media). It is separate from currently supported geometry:

| State | Interpretation |
|---|---|
| observed | Currently located with a supported canonical box; visibility may be detected or tracked. Some/all anatomical points may be unknown. |
| presumed_present | Previously established, currently unlocated; no sufficient departure evidence. Retain ID in selection UI, but do not draw a stale box or generate motion. No timeout alone establishes departure. |
| departed | Inferred outward boundary motion and subsequent absence. Can reenter; not proof of actual departure. Keep historical identity without assuming current location. |

Presence entries provide `id`, `role`, `state`, `presence_evidence`, `visibility`, `position`, `first_s`, `last_observed_s`, `departure_edge`, `available_points`, `unknown_points`. Events include `established`, `recovered`, `departure_inferred`, `reentry`. Inventory resets on scene change; object presence persistence is not implemented. Count observed, presumed and departed separately; do not count all as visible or assume missing geometry means zero people. The engine supports up to three people and three optional objects; this is a capacity, not a guarantee of exhaustive detection.

For a geometry sample, `entities[]` contains `id, role, box, center, status, confidence, points[]` with optional identity metadata. `box=[x1,y1,x2,y2]`, `center=[x,y]`; points have `id, xy, status, confidence` and optional `plausibility`. Unknown values are null. `connections[]` contains `id,type,source_id,target_id,source_xy,target_xy,vector,units,status,confidence`. Resolve endpoints by ID in that sample, including the special environment endpoint. Do not draw missing coordinates or infer missing limbs. Questionable anatomical evidence may be retained at reduced confidence; rejected geometry is unknown, raw evidence remains available. Stable anatomical schema is supplied by `capabilities.scene_presence.anatomical_schema`. This is projected pose, not verified 3D skeleton, facing or physical feasibility.

All geometry coordinates and pixel-derived vectors are in **source-image pixels**; origin upper left, x right, y down. Source dimensions are `[width,height]`; do not multiply source geometry by analysis scale again. Apply only your display transform (letterbox offsets, scaling, crop). Raw observations use analysis raster coordinates; convert component-wise by returned scale when comparing. Synchronize overlays by source timestamp/ordinal, not playback UI frame counter.

### Focals and prioritization

`/focals` returns selectable `target`, `region`, `point` candidates with `id, type, scene_id, member_ids, first_s,last_s,observations,relevance,preview` and role where applicable. Preview is initial supported geometry, not guaranteed current. Relevance currently favors longer observation counts (person weight 1, object .25; pair region uses co-observation count); it is not motion magnitude, importance, confidence or target role. Point relevance/count may be null. Empty selection automatically includes person target candidates; explicitly select existing target/region/point IDs, optionally weights. A region expands to member targets; a point selects that endpoint within its parent. Do not make arbitrary ROI or inferred identities into API focal IDs. A selected target can remain selected while unobserved. Re-read selection revision after new analysis. Consumer corrections are assertions, not verified identity, and do not alter raw evidence.

### Relationships and direction

| Relationship | Endpoints | Interpretation |
|---|---|---|
| intra_person | Named points on same person | Projected segment geometry and relative articulation, where supported. |
| person_person | Two person centers | Relative projected separation, bearing and movement; not proof of contact. Canonical pair order is ID-based, not dominant/active role. |
| person_environment | Person and special `environment` endpoint | Camera-compensated image-plane residual velocity where valid; no environment point position or physical world coordinates. |
| person_object | Person and optional non-person target | Projected relative geometry; object tracking must be enabled. A moving camera may create apparent object motion; no guarantee of actual independent motion or contact. |

For directed relationships, `vector` is target minus source; reversing endpoints reverses signed vectors (distance is unchanged). A projected bearing is 0° right, positive clockwise because y increases downward; a projected segment angle is not physical facing, yaw, pitch or roll. Use the actual series direction and units; do not treat lexicographic ID order as semantic role. Example: reference A at [100,100], B at [130,120] gives [30,20], distance ≈36.1 source px and bearing ≈33.7°. If both translate right by 10 px, their relative vector does not change; neither is necessarily stationary. Camera compensation for scale/rotation is conditional; simple pair subtraction cancels common translation only.

### Measurements and evidence layers

Use `/results` with explicit scope, relationships, focal IDs (or session selection), measurements, `reference.frame` and `motion_source`. Discover supported vocabulary and constraints from capabilities. `reference.source_id` / `target_id` filter directed series; they are not role-assignment APIs. Image frame is default; environment frame supports only velocity/relative_velocity with accepted camera fit. `motion_source=geometry` uses relationship geometry derivatives; `checked` uses checked local point evidence. They need not agree. Distinguish position, distance/proximity (separation in px, not metric proximity), direction/projected_angle (bearing of vector), displacement (change of relationship vector), velocity/relative_velocity, acceleration, angular_change/angular_rate/orbit_rate, approach_rate (signed separation rate; negative means approaching), and interval measurements amplitude/range/frequency/period/reversals/inactivity/synchronization. Interval statistics currently derive from separation tracks, not semantic activity; synchronization is correlation, not causal interaction. Read units and scope per series. No physical depth, ground plane, metric distance, 3D facing or automatic activity recognition.

Use `general_confidence`, per-series confidence/coverage and sample confidence/status together. Confidence is heuristic 0–1 evidence quality, not probability of accuracy. Coverage is available eligible samples / eligible samples, not duration or whole-video detection rate. Missing/filtered values are not measured zero; empty results are valid. Transformations (smooth/filter/scale/normalize/resample) and optional interpolation must remain separate from raw evidence. Do not interpolate across cuts, identity changes, exclusions or unsupported gaps; consumer should leave interpolation off unless its use and barriers are verified. Keep source timestamps and confidence, and label downstream estimates distinctly.

### Body-joint evidence policy (when advertised)

When `capabilities.body_joint_evidence` advertises revision `body-joint-evidence-v1`, the engine requires a finite model score of at least .70 at detection refresh for the 12 body joints (shoulders, elbows, wrists, hips, knees, ankles); original geometric validity requirements still apply. The five facial landmarks retain the previous policy. This gate does not change the original capture evidence used for identity admission. Subsequent propagation, association, camera estimates and anatomy-derived motion may change; do not interpret raw observation coordinates as a pre-gate anatomical archive. Missing body points and unsupported connections should remain unknown rather than being reconstructed by the consumer. No calibrated visibility probability, guaranteed physical absence, or additional head/neck geometry is implied. Independent box and visual motion remains available when supported even if anatomical motion is unavailable. In research, the gate reduced false cropped-out body joints by 84% on four workout clips; some correctly placed visible body points were lost and paired anatomical motion coverage declined in DanceTrack. Do not substitute motion sources silently: retain provenance, units and unknown states. v12 external API acceptance passed; the constructed 30 Hz occlusion fixture still fragmented one identity. The v11 previous-engine option does not advertise this body-joint policy.

### Independent gross motion (when advertised)

In v11 and compatible future profiles, check `capabilities.gross_motion.geometry` and supported revision; do not require a specific profile string. Each supported person geometry entity has `gross_motion` with `profile`, `box_center_px`, `box_velocity_px_s`, `visual_velocity_px_s`, `box_environment_residual_px_s`, `visual_environment_residual_px_s`, `visual_support`, `camera_status`, `continuity`. Top-level `experimental_gross_motion.pairs[]` contains source/target entity IDs and the four velocity/residual vectors (target minus source). Values in geometry are source pixels or source pixels/s; in observations they are analysis pixels or analysis pixels/s. Gross evidence is additive, not a replacement for anatomy or existing connections. Box-center motion measures clipped visible box displacement; visual motion uses median forward/backward-checked local texture displacement, excluding competing person boxes, at least five supporting points. Neither is guaranteed physical body-center or surface motion. Camera residual requires an accepted estimate; unknown camera compensation is null, not zero. No derivative across missing observations, identity evidence changes or cuts. Read these fields directly from geometry; current interpretation API accepts only geometry/checked motion_source (gross motion is not yet a selectable interpretation source). Use capability discovery and gracefully omit unsupported optional fields.

### Reference and active target terminology — interpretation guidance, not current API fields

- **Reference target:** the selected semi-fixed spatial reference for an interaction. It can move; compensate its translation when calculating relative motion. Maintain continuity within an interaction when evidence allows.
- **Active target:** the target producing the motion of interest; it can change as activity changes. It is not necessarily the reference target. Neither label means biggest box, highest detector score or first ID.
- **Interaction interval:** proposed future additive grouping within a scene by sustained relevant target count and reference target. Transient detection loss or changes in active target alone should not create a new interval. No such engine-provided interval or reference/active classification is exposed today. Consumer-defined role annotations must be explicitly identified as consumer interpretation.
- One relevant person: prioritize individual anatomical and environment-relative motion. Two related persons: prioritize interpersonal relative motion, retain both individual and environment-relative evidence. Do not silently discard valid motion because the target is less active. For ambiguous scenes or additional people, expose engine candidates and let consumer choose supported focals. Do not force an exact target count.

Recommended UI: present the scene list and persistent person inventory; separate observed geometry from retained identities; show selectable regions/targets/points with stable IDs and unknown states; visualize supported connections with source-coordinate overlays; select measurement series by scene and directed endpoints; distinguish image motion, camera residual, gross visual/box motion and anatomical evidence. Avoid declaring a target stationary or an interval ended solely because its geometry is missing.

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
