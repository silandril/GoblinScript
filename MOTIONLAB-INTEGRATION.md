# MotionLab consumer integration (functional alpha 0.1)

This is an opt-in integration contract for a separate, local motion-analysis service. It is not an instruction to replace an existing engine, alter current workflows, or add a mandatory dependency without an explicit implementation task.

## Current integration checkpoint — December 13, 2026

The default provider is `motionlab-identity-registry-exp-13`; the default Normalized Motion Signal (NMS) trajectory policy is `visual-refined-v4`. These are diagnostic version identifiers, not consumer compatibility requirements: discover the actual API version, engine profile and advertised features at startup. The preceding engine implementations and NMS policies remain optional comparison paths.

V13 adds retrospective participant consolidation for the intended one- or two-person scenes. It passed 28 integrated API runs, 14 exact parity comparisons with the research candidate, 112 existing interpretation calls and 16 regression checks. Actual default external socket acceptance subsequently passed all 20 analyses across v13 and v12 and all seven launch configurations. In two repeated long-scene controls, v13 consolidated 17 and six reported identities respectively to two, restoring recommended NMS in both. Long-scene NMS still uses center-only refinement when scoped visual decode exceeds capacity; these repeated controls are not independent accuracy evidence. In eight representative cases the candidate reduced scenes reporting more than two established people from four to zero and increased recommended automatic NMS results from seven to eight; eight matched observations were withheld in one case, and two pair cases still lacked sufficient detection. The benchmark is limited and does not establish universal identity accuracy. Do not treat this checkpoint as final qualitative or production acceptance.

For integration or review, read the output hierarchy and NMS implementation reference below, particularly the feature-intent table, explicit and manual focal selection, source-pixel overlays, adaptive timeline, crossing timing, and uncertainty semantics. Use a fresh analysis after updating the provider; keep missing evidence distinct from zero motion, and do not infer physical lean, tilt or lateral rotation from projected measurements. Record the actual profile, trajectory policy, scope, selected IDs and problematic timestamps for reproducible feedback. Preserve the consumer's existing workflows unless a separate implementation task authorizes changes.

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


The default API engine is the revised scene identity registry with strict participant consolidation, independent gross-motion evidence and body-only anatomical evidence gating (profile `motionlab-identity-registry-exp-13`). Use `--previous-engine` for preceding v12, `--registry-v11` for historical v11, `--registry-v10` for historical v10, or `--legacy` for the original `motionlab-consolidated-1` engine. `--identity-registry` and `--participant-candidate` explicitly select v13. v11 passed external API acceptance; v12 passed 64 research runs and 16 regression checks. v12 external API acceptance passed (six analysis runs and five launch configurations). The existing `--identity-registry` flag remains supported as an explicit selection of the default. The registry was externally validated on constructed 720p30 transport at 6 and 30 Hz; natural-motion accuracy remains under evaluation. The experimental profile uses approximately five pose refreshes per second (v10) and a four-second candidate identity-link horizon, derived from median decoded sample spacing. It consolidates scene-local identities retrospectively, preserves raw evidence under `raw_evidence` in observations, and may use the independent person detector even with object tracking disabled. Scene observations are spooled to temporary SQLite storage with no fixed scene-frame or tracklet ceiling; identity resolution and projection retain the actual scene boundary. Existing decoder/cache/disk and interpretation request capacity limits still apply. Cache compatibility is profile-specific. Use only after the active research test finishes.


When `capabilities.participant_assignment` is present, v13 attempts to consolidate fragmented Person identities using scene-local visual and geometric evidence. `supported_participants: 2` describes intended scope, not a guaranteed output count. A sufficiently distinct coobserved pair is required; unresolved scenes can retain the prior registry, and ambiguous observations may remain provisional. The consumer must use established canonical targets from the focal inventory, not raw detections as additional Persons. Do not merge targets, assume every detected person is an interaction participant, or fabricate motion across identity discontinuities. If the engine returns unresolved or excess identities, preserve diagnostic evidence and report the provider issue. The detector's existing `limits.max_people` remains a raw processing limit, not a promised canonical participant count. No new model or paid service is required.

For the registry profile, `/v1/capabilities` advertises disk-backed scene storage and the absence of fixed scene ceilings, and all profiles advertise `max_result_samples`. `/geometry` includes `identity_revision`, `identity_discontinuities`, per-entity `identity_status` and `identity_evidence_id`; the first geometry frame of each scene and scene metadata expose identity summary counts. These are diagnostics, not calibrated identity certainty. Keep canonical IDs for selection and display; raw evidence IDs are provenance only. Never infer a motion derivative across an identity discontinuity. Provisional observations remain in `/observations` rather than becoming selectable targets.

## Compatibility policy — required for every consumer

The API contract version and engine profile are separate. The current API version is `0.1`; `engine_profile` identifies the perception implementation and cache compatibility, not the API contract. The current default profile is `motionlab-identity-registry-exp-13` **for information only** and will change during development.

- Never require an exact engine profile string, a particular `exp-N` suffix, or a minimum numerical profile revision. Remove existing checks requiring `motionlab-identity-registry-exp-4`; do not merely replace the literal with v10.
- Check the API version against versions actually supported by the consumer (currently `0.1`), then query authenticated `GET /v1/capabilities`. If canonical person identity/geometry is required, require `identity_registry.geometry_identity_metadata == true`. If persistent scene inventory is required, check `scene_presence` and supported states/schema. If anatomical plausibility metadata is required, check `motion_plausibility` and supported revision. Check requested relationships, measurements, transformations and limits against capabilities.
- Accept any engine profile, including unfamiliar future profiles, whose actual API version, capabilities and response schemas satisfy the workflow. Reject unsupported contract versions or missing required capabilities with a diagnostic naming the actual incompatibility. Do not tell the user to update merely because the profile differs from an example.
- Verify that startup, health and capabilities describe the same running service. This is a consistency check, not an engine revision pin. Record the actual profile for diagnostics and include it in consumer-owned persisted analysis/cache compatibility keys along with source identity, analysis options and relevant contract/schema versions. Never reuse incompatible evidence or spoof a profile. Restart owned services and reanalyze after an engine update; IDs are scoped to their analysis and scene.
- Launch with normal default arguments (no profile flag). Use `--previous-engine` only for an explicitly requested preceding v12 workflow, `--registry-v11` for historical v11, `--registry-v10` for historical v10, or `--legacy` for the original engine. `--identity-registry` remains accepted.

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
5. Present the engine-proposed target, region and point candidates; ordinary selection is not arbitrary ROI drawing. NMS separately supports one explicit scoped manual point (see below). GET `/v1/sessions/{sid}/selection`; PUT the same route with `{"expected_revision":<current revision>,"focal_ids":[<returned IDs>],"weights":{}}`. Empty focal selection uses automatic selection. Weights are optional 0–100 priorities keyed by returned focal IDs. A new active analysis resets selection and corrections; reread current revisions.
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

In v11 and compatible future profiles, check `capabilities.gross_motion.geometry` and supported revision; do not require a specific profile string. Each supported person geometry entity has `gross_motion` with `profile`, `box_center_px`, `box_velocity_px_s`, `visual_velocity_px_s`, `box_environment_residual_px_s`, `visual_environment_residual_px_s`, `visual_support`, `camera_status`, `continuity`. Top-level `experimental_gross_motion.pairs[]` contains source/target entity IDs and the four velocity/residual vectors (target minus source). Values in geometry are source pixels or source pixels/s; in observations they are analysis pixels or analysis pixels/s. Gross evidence is additive, not a replacement for anatomy or existing connections. Box-center motion measures clipped visible box displacement; visual motion uses median forward/backward-checked local texture displacement, excluding competing person boxes, at least five supporting points. Neither is guaranteed physical body-center or surface motion. Camera residual requires an accepted estimate; unknown camera compensation is null, not zero. No derivative across missing observations, identity evidence changes or cuts. Read these fields directly from geometry or use the explicit gross_visual/gross_box interpreted velocity sources when advertised by capabilities.gross_motion.interpretation_motion_source. See the gross-motion interoperability section below for restrictions. Use capability discovery and gracefully omit unsupported optional fields.

### Reference and active target terminology — interpretation guidance and NMS roles

- **Reference target:** the selected semi-fixed spatial reference for an interaction. It can move; compensate its translation when calculating relative motion. Maintain continuity within an interaction when evidence allows.
- **Active target:** the target producing the motion of interest; it can change as activity changes. It is not necessarily the reference target. Neither label means biggest box, highest detector score or first ID.
- **Interaction interval:** consumer-defined additive grouping within a scene by sustained relevant target count and reference target. Transient detection loss or changes in active target alone should not create a new interval. No automatic engine-provided interaction segmentation is exposed today. NMS recommends an initial Reference and Active focal pair for an explicit consumer-defined interaction ID and bounded sampled interval; role and relationship ambiguity are exposed. Consumer-defined role annotations must be explicitly identified as consumer interpretation.
- One relevant person: prioritize individual anatomical and environment-relative motion. Two related persons: prioritize interpersonal relative motion, retain both individual and environment-relative evidence. Do not silently discard valid motion because the target is less active. For ambiguous scenes or additional people, expose engine candidates and let consumer choose supported focals. Do not force an exact target count.

Recommended UI: present the scene list and persistent person inventory; separate observed geometry from retained identities; show selectable regions/targets/points with stable IDs and unknown states; visualize supported connections with source-coordinate overlays; select measurement series by scene and directed endpoints; distinguish image motion, camera residual, gross visual/box motion and anatomical evidence. Avoid declaring a target stationary or an interval ended solely because its geometry is missing.


## Normalized Motion Signal (NMS) — consumer implementation reference

### Purpose and intended use

NMS converts the changing separation of two automatically recommended or explicitly overridden focal endpoints into a bounded, time-aligned 0–100 signal. It is intended for consumer applications that need a simple motion representation without implementing their own perception, normalization, or timeline simplification. The existing observation, geometry and interpreted-result routes remain available for diagnosis and detailed measurements. NMS is an additive alpha feature, not a replacement for those routes, a semantic action classifier, or a physical 3D measurement.

| Feature | Why it exists | Intended consumer use |
|---|---|---|
| Scene and interaction scope | Avoid combining unrelated motion or normalization ranges | Select one scene and a meaningful bounded interval within it; use a consumer-owned interaction ID |
| Automatic focal A/B | Produce an initial estimated signal without requiring consumer point selection | Display MotionLab's recommended Reference and Active points and their evidence; permit explicit override |
| Manual focal | Handle an unidentified moving feature or a useful environmental reference | Replace exactly one endpoint with a single scene/interaction-scoped click |
| Primary normalized separation | Express compression and expansion on a consistent within-interaction scale | Plot or consume values 0–100 with timing and evidence state |
| Raw distance and fitted envelope | Explain what the normalized values mean and reveal unreliable fits | Inspect projected distances, range, clipping and coverage before using the signal |
| Crossing events | Describe traversal timing without imposing a fixed time sampling rate | Analyze movement through successive position levels and direction reversals |
| Shared adaptive timeline | Reduce redundant samples without losing required geometry or state changes | Reconstruct supported channels at playback time using the explicit interpolation rules |
| Endpoint overlays | Make focal choice and tracking visually verifiable | Draw both endpoints and a connecting line over source media |
| Independent orientation channels | Describe changes not explained by separation alone | Treat provisional projected lean separately for each endpoint; leave unsupported attributes unavailable |
| Native evidence view | Enable diagnosis, validation and downstream choices without reconstructing discarded evidence | Page exact sampled endpoint positions, raw distances, channel states and raw projected angles |

### Discovery, hierarchy and endpoint selection

Require the supported API version, authenticated capabilities and response schema, not a fixed engine-profile name. NMS is currently advertised by the default perception implementation. The previous engine remains optional and must not be assumed to support NMS. Check that `capabilities.nms.result_type == "nms"`, that its revision and views are supported by your client, and that the requested focal/secondary types are available. The accepted alpha revision is named `nms-api-v1-candidate`; response schema is `motionlab.nms.v1`. The suffix is deliberate: signal coverage and natural-scene accuracy remain provisional. When absent, disable this feature rather than manufacture a substitute signal.

The hierarchy is source media → analysis (immutable evidence ID) → engine-detected scene → consumer-defined interaction interval → selected focal A/B → timestamped result. A scene is an engine continuity boundary, not necessarily a single activity. An interaction ID is a nonempty consumer string (1–128 characters) attached to an explicit interval; the API does not automatically segment or classify interactions, nor persist a registry of consumer interaction IDs. A person target is a scene-local canonical identity, a region is a selectable grouping (single-person region or multi-person region), and an individual point is an anatomical landmark belonging to a target. A reference target need not be motionless; an active target is the one producing motion of interest. NMS automatically estimates these roles by default; the consumer may override them. A is the designated reference endpoint and B its active partner; scalar separation is symmetric. Do not equate the interaction axis with instantaneous velocity.

Retrieve `/v1/analyses/{aid}/scenes`, `/focals`, and paged `/geometry` first. Automatic NMS does not require explicit inventory IDs; for an override select returned inventory IDs, not guessed labels or raw evidence IDs. Supported NMS endpoints are person target IDs (center), a single-person region ID (same center), or individual supported joint IDs advertised by `nms.supported_points`: left/right shoulder, wrist, hip and ankle. The endpoint must be in the selected scene and inventory. A multi-person region is not a single unambiguous endpoint; show its member targets separately. The underlying research can calculate shoulder/hip midpoints, but those are not selectable public inventory IDs in this revision. Two distinct landmarks of the same person may be selected. Target center and its single-person region are identical definitions and cannot form a pair. Do not fabricate a point for an occluded body part.


### Automatic recommendation — default NMS workflow

When `capabilities.nms.recommendation.default` and `omit_focals` are true and the advertised recommendation revision is supported (currently `nms-focal-recommendation-v4`; v3 remains supported for previous policies and capacity-limited requests), omit the entire `focals` field from the NMS request. Do not supply null, an empty map or a manual anchor in automatic mode. MotionLab selects the initial estimated Reference point (A) and Active point (B), calculates the NMS result and returns endpoint coordinates and selection evidence. The caller still specifies the existing scene and bounded interaction; it need not choose initial points. Example:

```json
{
  "result_type":"nms",
  "analysis_id":"analysis-id-from-analysis-job",
  "evidence_id":"evidence-id-from-analysis-metadata",
  "scene_id":0,
  "interaction_id":"interaction-01",
  "start_source_frame":120,
  "end_source_frame":240
}
```

The provisional recommendation policy:
- Consider persistent or intermittently supported person centers. Examine up to six plausible tracks with at least 0.30 s continuous evidence; evaluate at most three people for focal selection. Person-person candidacy requires at least 0.30 s and 20% of the interval of distinctly co-observed boxes across supported edges. Reject near-identical boxes (intersection-over-union at least .70 and center distance at most .15 of the smaller box diagonal) rather than excluding ordinary overlapping or cropped bodies. These are heuristic candidacy criteria, not identity adjudication or semantic proof.
- Prefer eligible center pairs; if none meets the separation qualification, evaluate supported center/limb alternatives for the same candidate people. Favor qualifying separation, then center pairs, continuity coverage and bounded span. Assign A to the less mobile endpoint and B to the more mobile endpoint using median jointly-supported projected speed; near ties use deterministic ordering and flag role ambiguity. This is a projected-motion heuristic, not proof of dominant activity or physical stationarity. A single pair remains fixed throughout the selected interval.
- For a single supported person or no eligible interpersonal pair, attempt an environmental reference A and person center B. Decode the scoped original media, verify its identity, with the refined default, mask observed person boxes before detecting up to four scenic corners at each of the midpoint and quarter-interval candidate frames (at most twelve candidates), and track each bidirectionally with checked optical flow. Only one reference anchor is returned; the raw-v1 policy retains the previous midpoint-only search. Stop on lost evidence, gaps or person-box overlap; do not reacquire. Rank using existing separation qualification, coverage and projected reference speed. The same evidence gates and decode capacity apply as for a manual anchor. This estimates a trackable feature, not a stationary world point or a guaranteed relevant interaction object. Uncertain multiple-person hypotheses are flagged. No automatic substitution of within-person movement.
- If evidence cannot support the selected relationship, keep available endpoint evidence and return unavailable normalized separation. An ambiguous relationship does not prove a solo scene, and insufficient separation does not prove no movement. The engine does not switch focal points mid-interval or lower separation quality requirements to force an output.

The result summary includes `recommendation` in addition to existing fields. In automatic mode it contains `mode:"automatic"`, revision, status, relationship, selected (A/B IDs, same as focal_ids), persistent_person_count, considered_person_ids, candidate_count, relationship_evidence, relationship_ambiguous, role_basis, role_ambiguous, limitations, and where available selected_evidence, alternatives and automatic_anchor. Selected_evidence reports envelope_status, coverage, span and median_projected_speed (image diagonals/s in A/B order). Relationship_evidence lists candidate pair IDs, distinct_coobserved_s, distinct_coobserved_fraction and eligible. Alternative pairs are diagnostic candidates, not already computed NMS timelines. Status recommended indicates a qualifying envelope, not semantic correctness. Other final statuses include insufficient_signal, no_environment_reference, no_supported_person and environment_decode_capacity. Explicit requests return recommendation mode explicit, status consumer_selected. The consumer must inspect both recommendation and envelope_status and render unknown values accordingly.

An illustrative automatic person-person summary subset:

```json
{
  "focal_ids":{"A":"s0:e1","B":"s0:e2"},
  "envelope_status":"valid",
  "recommendation":{
    "mode":"automatic","revision":"nms-focal-recommendation-v4",
    "status":"recommended","relationship":"person_person",
    "selected":{"A":"s0:e1","B":"s0:e2"},
    "relationship_ambiguous":false,"role_ambiguous":false
  }
}
```

For an automatic environmental reference, focal_ids.A and recommendation.selected.A are null because the feature is not an engine inventory ID. A valid feature is identified by `recommendation.automatic_anchor` (slot A, kind environment, source_frame, xy_source_px) and native A coordinates/provenance automatic_environment, with status automatic_anchor at the anchor frame and tracked elsewhere when supported. Null focal ID alone does not mean the endpoint is missing; inspect the anchor metadata and actual native/compact coordinates. Without an anchor, the unavailable endpoint coordinates are null. The automatic scenic point is not a consumer correction.

Consumer override workflow: show the initial estimated pair and connecting line at source-media times. Accept it, or submit the same scoped request with an explicit `focals:{"A":id,"B":id}` using actual inventory IDs. To choose an arbitrary point, provide an explicit pair with one null slot plus the single manual anchor object described below. If retaining an automatic environmental reference while changing the person endpoint, the existing anchor's exact frame and source-pixel coordinates can be resubmitted as a manual environment anchor (tracking is rerun; original automatic evidence is not mutated and its person-box exclusion policy is not guaranteed for a manual request). Two manual slots are not supported. For undo, retain the original result or original request; an omitted-focals request reruns automatic recommendation. Keep each choice scoped to that interaction. Do not use session selection as a substitute for NMS request selection.


### NMS trajectory policy — refined default and raw comparison

Discover `capabilities.nms.trajectory_policy`. The default is `visual-refined-v4` (v3 plus bounded automatic environmental reference retry only when initial tracking coverage is incomplete). Previous policies remain selectable as `visual-refined-v3` (original scenic search with the same 512 MiB scoped decode capacity and limb veto), `visual-refined-v2` (original 128 MiB RGB capacity with limb veto), `visual-refined-v1` (same refined geometry and scenic search, without the limb veto) and `raw-v1` (original geometry and scenic search). These are NMS result policies, not perception engine profiles. Omit `trajectory_policy` to use the revised default, or add `"trajectory_policy":"raw-v1"` at the top level of an otherwise identical NMS result request to reproduce the earlier geometry-based policy. Applies to automatic, explicit and manual focal requests. Existing perception observations, geometry, identity and non-NMS motion sources remain unchanged.

Why this exists: raw anatomical and clipped-center estimates can jitter even when a target does not move. The revised policy uses checked gross visual displacement to constrain whole-person center trajectories and checked local visual displacement to refine independently moving supported joint positions. Every position remains bounded near its original estimate; unsupported samples, identity gaps and continuity boundaries remain unsupported. This is scoped offline refinement, not a guarantee of anatomical accuracy or recovery of missing identities. The consumer does not have to combine visual and anatomical evidence itself. Projected lean retains the raw torso anatomy and uses the selected interaction axis. Manual anchor tracking remains independent.

Automatic recommendation v4 adds a narrow contradiction-only veto before considering a center/limb fallback: reject a limb candidate only when checked local motion relative to whole-person visual motion covers at least 60% of the interval, includes a continuous run of at least 0.75 s and 30% of the interval, and robust relative-motion span is at most 0.003 source diagonals across supported runs of at least 0.20 s and three samples. Missing visual corroboration is not evidence of rest and does not disqualify a candidate. This guards against normalization of spurious anatomical jitter; it does not prove the selected limb is semantically relevant. Center pairs, scenic selection, explicit inventory endpoints and manual anchors are unchanged. Discover `capabilities.nms.recommendation.available_revisions`; inspect actual result `recommendation.revision`, `limb_veto_status` (available or unavailable_capacity for v2 automatic requests), and optional `limb_vetoes` diagnostic records for rejected focal IDs and checked support/span. Repeated records can arise when a focal is evaluated with different partners; they are not distinct people. If decoding exceeds capacity, v2 uses v3 recommendation without the veto and reports unavailable_capacity. Explicit requests do not run the veto.

The result summary includes `trajectory` with `policy`, `status` and `counts`. Status is `complete` when the revised policy decoded the scoped video, `center_only_capacity` when the decoded RGB capacity was exceeded and only gross center refinement was attempted, or `raw` for the prior policy. Complete means execution completed, not that every position was refined or that separation is valid. Counts are diagnostic (for example center_visual_edges, joint_visual_edges and refined_samples when present). Use the result's own native and compact coordinates for overlays: a changed engine focal has native provenance `engine_visual_refined`, while an unchanged engine point has `engine`. The corresponding compact coordinate state is `tracked:engine_visual_refined` or `tracked:engine`. Refined coordinates need not equal the raw geometry route. Manual and automatic environment provenance remains as documented below. Never derive the signal from raw coordinates when the result uses refined coordinates.

The default verifies source identity before and after scoped media decode. V4 and v3 keep the existing in-memory path for up to 128 MiB decoded RGB and uses temporary disk-backed RGB storage for larger scopes, up to 512 MiB per request or the smaller server spool limit. Available disk space is checked; at insufficient capacity, center-only refinement remains available and the result explicitly reports the reduced mode; automatic environment selection may report environment_decode_capacity. A manual anchor still requires actual scoped decoding and fails explicitly if capacity is insufficient. Temporary spools are request-local and deleted on success, cancellation or failure. Two concurrent NMS requests can use up to 1 GiB of logical temporary RGB storage plus other process/storage usage; grayscale arrays and filesystem cache still consume RAM. The integrated v3 policy passed all five candidate parity comparisons, both short-scene v2 compatibility comparisons, all three long-scene full refinements, manual reference tracking and reduced-capacity fallback. External consumer socket acceptance subsequently passed: all ten v2/v3 comparisons exactly reproduced the integrated semantic summaries and sample views; long manual reference coverage, concurrent result parity, in-flight cancellation, recovery, evidence preservation, temporary-file cleanup, authentication and owned shutdown passed. V13 perception and visual-refined-v3 NMS passed external validation at the preceding checkpoint. V4 is the externally validated revised default. All 18 external API comparisons reproduced staged integration, including explicit legacy v3 and implicit/explicit v4; concurrent parity, cancellation, recovery, long manual v3/v4 parity, evidence immutability, cleanup and shutdown passed. V4 preserves full-coverage reference selections, retries with up to 24 additional candidates only on incomplete coverage, and adopts a new reference only if it qualifies and improves coverage or recovers a previously unqualified result. It does not lower qualification thresholds or infer a stationary world point. Discover `max_bytes_by_policy` and `disk_backed_policies` in trajectory capabilities; the legacy `previous_policy_max_bytes` field refers to v2/v1/raw. The long-scene manual and automatic environmental reference both achieved complete coverage on the repeated single-person control; this does not establish general accuracy. The research candidate passed concurrent output parity, cancellation, failure recovery, and cleanup; on a reused 752-frame control, sampled process working set peaked at approximately 907 MiB serial and 1,303 MiB for two concurrent requests, not a guaranteed bound. Record the actual trajectory policy and status with stored result data and use the same policy when comparing requests. The NMS API revision/schema and perception profile have not changed; capability discovery distinguishes the added policy. No additional consumer-selected anchor is required.

### Explicit override request, result lifecycle and practical example

All requests use the usual local bearer authorization. The following IDs and numeric values are illustrative; substitute actual inventory IDs and exact sampled source-frame ordinals returned by geometry, not sample-array offsets or guessed video times.

```http
POST /v1/sessions/{sid}/results
Content-Type: application/json

{
  "result_type": "nms",
  "analysis_id": "analysis-id-from-analysis-job",
  "evidence_id": "evidence-id-from-analysis-metadata",
  "scene_id": 0,
  "interaction_id": "interaction-01",
  "start_source_frame": 120,
  "end_source_frame": 240,
  "focals": {"A":"s0p1", "B":"s0p2/left_wrist"}
}
```

Both bounds are **inclusive exact sampled source-frame ordinals**, within the same existing scene. Select a sufficiently long meaningful interaction; never split just because one person briefly disappears. The current limit is 1,000 sampled frames per interaction request (not per scene), 64 MiB selected observation evidence, and up to 512 MiB decoded scoped RGB raster under v4 or v3 (128 MiB under v2/v1/raw), or the smaller server spool limit, for visual refinement and automatic/manual reference tracking, subject to available disk space. At 6 Hz, 1,000 sampled frames spans approximately 166.5 seconds if sampling is regular. If necessary, select shorter meaningful interactions, acknowledging that each has an independent envelope; do not concatenate independently normalized results as a single absolute distance scale. NMS rejects nonempty session selection weights/focal IDs, aliases or exclusion controls instead of ignoring them. Use the existing revision-aware control routes to clear those controls explicitly if appropriate, or use a separate session on the same evidence; do not overwrite unrelated user corrections silently. NMS requests use automatic focal selection unless the request explicitly supplies focal IDs; manual requests require an explicit pair. Do not send legacy transformation, measurement, interpolation or motion_source fields in an NMS request.

The POST returns HTTP 202 and `{"result_id":"...","job_id":"...","state":"queued"}`. Poll `GET /v1/jobs/{job_id}`; only use results after succeeded. Failed, cancelled and pending are not valid result data. For cancellation POST the existing job cancel route. The result summary at `GET /v1/results/{rid}` includes the request, analysis/evidence identifiers, control revision snapshots, result_type, schema/revision, scope, source_scope, source_size, analysis_size, scale, coordinate_system, coordinate_mapping, coordinate_channel_encoding, metric, envelope_method, envelope_status, envelope, coverage, compact metadata, focal_ids, resolved focals, recommendation, trajectory, sample_counts, secondary_status, tilt_status, lateral_rotation_status and limitations. This is not the legacy series/interval schema.

```json
{
  "result_type":"nms",
  "schema":"motionlab.nms.v1",
  "revision":"nms-api-v1-candidate",
  "state":"ready",
  "source_scope":{"scene_id":0,"interaction_id":"interaction-01",
    "start_source_frame":120,"end_source_frame":240,"bounds":"inclusive_sampled"},
  "source_size":[1280,720],
  "analysis_size":[384,216],
  "scale":[3.3333333333333335,3.3333333333333335],
  "coordinate_system":"source_image_pixels",
  "coordinate_mapping":"existing_api_axis_scale",
  "coordinate_channel_encoding":"percent_of_axis_size",
  "metric":"projected_source_diagonal",
  "envelope_method":"quantile",
  "envelope_status":"valid",
  "envelope":{"lower":0.1,"upper":0.3,"span":0.2},
  "coverage":0.8,
  "sample_counts":{"compact":12,"native":25,"crossings":15},
  "secondary_status":"experimental_projected_lean_raster_up",
  "tilt_status":"unsupported","lateral_rotation_status":"unsupported"
}
```

This is an illustrative subset of a summary; the full response also includes the other fields described above. Fetch the three views independently through `GET /v1/results/{rid}/samples?view=compact|native|crossings&cursor=0&limit=200` (choose one view at a time). The default view is compact; limit 1–1000. Follow each view's own next_cursor until null. Cursors are opaque offsets for that result/view; do not share across views or analyses. Response is `{"items":[...],"next_cursor":null}` on the last page. Results are session-memory resources; persist any needed data in consumer storage with source identity, profile, evidence ID, request, schema/revision, dimensions and original timing. Delete finished results with `DELETE /v1/results/{rid}`; per-session result limit is 16 and all results share the server's retained-row capacity (500,000). Closing a session removes its results; it does not erase immutable perception cache.

### Primary separation, coverage and crossing timing

For each supported sampled frame, let A and B be source-pixel coordinates. Raw distance is Euclidean projected pixel separation divided by the source-image diagonal (dimensionless); pixel distance can be recovered by multiplying by that diagonal. The fitted envelope is the unsmoothed time-weighted 5th/95th percentile of the eligible continuous distance observations in the same interaction. The provisional quality gates require at least 60% continuous elapsed-time coverage, 0.75 seconds supported duration, and envelope span at least 0.02 image diagonals. Isolated valid samples do not contribute supported elapsed duration. A gap exceeding 0.25 seconds, missing endpoint, identity discontinuity or scene boundary must not be bridged. Sampling below 4 Hz may inherently prevent continuous NMS edges even when visible geometry exists; use sufficient actual sampling cadence (6 Hz default, higher when justified and supported by the source), not invented upsampling.

For a valid envelope, normalized separation = 100 × (raw distance − lower)/(upper − lower), clipped to [0,100]. Native raw_separation retains distance, unclipped, value, status and continuous. A value of 0 is lower-envelope compression, **not proof of contact**. 100 is upper-envelope separation, **not an absolute or physical maximum**. 50 is envelope midpoint, not a neutral body pose. Clipped samples retain unclipped values; statuses include valid, clipped_low and clipped_high. Missing distance is null. An insufficient_coverage or insufficient_span envelope makes normalized separation unavailable even if individual endpoint positions or raw distances exist. Do not treat null as zero or stretch small noisy motion into a full-range signal. A valid result job may have no valid primary separation; inspect envelope_status and coverage before consuming it. Amplitude of the fitted separation is envelope.span in diagonal units; raw extrema can be inspected in native rows.

Crossings are derived from native unclipped separation through levels 0, 10, …, 100. Each crossing contains time_s, value (level), direction (expanding/compressing), segment (continuity run), estimated (interpolated inside the edge versus at a sample), and elapsed_since_previous_crossing_s (null for first in a run). Direction denotes changing scalar separation, not screen heading, speed or self-rotation. Multiple levels can be crossed within one adjacent supported edge and levels may repeat after reversal. No crossing is invented simply because a signal resumes on the other side of a level. Crossing events do not define the secondary-channel clock; use time_s.

### Shared adaptive timeline and overlay

Compact rows have one shared time_s and source_frame, with channels separation, A_x, A_y, B_x, B_y, A_projected_lean and B_projected_lean. Each channel has value, state, continuous. The coordinate channels are percentages of the corresponding source axis (not the distance-normalization scale): x_source = A_x × source_width/100, y_source = A_y × source_height/100. Use B analogously. Native coordinates are already source pixels; do not multiply by scale again. The source origin is the upper-left; x right, y down. Apply the consumer's own display scaling and letterbox offsets when rendering the original media, using source dimensions and the correct source presentation timestamp/ordinal. The API supports resize-only analysis mapping, not arbitrary crop/rotation/display transformations. A JPEG preview can help the user select an anchor but is not analysis input.

Example compact row (illustrative):
```json
{"time_s":4.0,"source_frame":120,"channels":{
  "separation":{"value":50,"state":"valid","continuous":false},
  "A_x":{"value":25,"state":"tracked:engine","continuous":false},
  "A_y":{"value":50,"state":"tracked:engine","continuous":false},
  "B_x":{"value":47.94695,"state":"tracked:engine","continuous":false},
  "B_y":{"value":50,"state":"tracked:engine","continuous":false},
  "A_projected_lean":{"value":50,"state":"suppressed","continuous":false},
  "B_projected_lean":{"value":null,"state":"unknown","continuous":false}
}}
```

This row places A at (320,360), B approximately (614,360) in a 1280×720 source; draw the connecting line only when both positions are supported. An unknown endpoint is not a fixed point at (0,0). Keep both positions even during common translation with constant separation. Native rows expose frame (analysis sample index), source_frame, time_s, A/B objects (xy_source_px, status, provenance, continuous), raw_separation, channels and secondary A/B. A native row example showing its key components:
```json
{"frame":24,"source_frame":120,"time_s":4.0,
 "A":{"xy_source_px":[320,360],"status":"tracked","provenance":"engine","continuous":false},
 "B":{"xy_source_px":[613.72096,360],"status":"tracked","provenance":"engine","continuous":false},
 "raw_separation":{"time_s":4.0,"distance":0.2,"value":50,"unclipped":50,"status":"valid","continuous":false},
 "secondary":{"A":{"time_s":4.0,"raw_angle_deg":3,"value":50,"state":"suppressed","continuous":false},
              "B":{"time_s":4.0,"raw_angle_deg":null,"value":null,"state":"unknown","continuous":false}}}
```
Native rows also contain the full channels map as in the compact example; raw-distance figures are rounded for illustration. Consult live schema/data.

For playback, find adjacent compact timestamps bracketing the desired time. Only linearly interpolate a channel if it is listed in compact.linear_channels, both values are nonnull, the later row marks continuous true and the states are compatible. Otherwise show the exact sampled value at its timestamp or unknown between samples; no hold, extrapolation or silent bridging. Preserve native rows for exact evidence inspection. The compact tolerances are channel-specific: separation and projected lean use 2 normalized units; each coordinate axis tolerance is 100 × 2/(axis_size × √2), giving a combined maximum 2 source pixels of sampled reconstruction error per endpoint. These are bounds relative to accepted native geometry, not physical tracking accuracy and not a guarantee about unobserved motion between samples. Do not derive the primary signal from interpolated coordinates, force a fixed reduction ratio or discard keys at state changes.

### Manual focal workflow: unidentified moving point or environmental reference

Use an arbitrary scene point when an intended feature is not in the engine inventory, or when one relevant person interacts with the scene. Choose a textured feature attached to the intended reference, not empty background or a fixed screen coordinate. For example, select a person's hip or wrist as A, and a visible bench corner as B. Obtain the exact sampled source-frame ordinal from geometry and the click's source pixels (invert display scaling/letterboxing). Send the same request with one slot replaced by null and one manual anchor:
```json
{
  "result_type":"nms",
  "analysis_id":"analysis-id-from-analysis-job",
  "evidence_id":"evidence-id-from-analysis-metadata",
  "scene_id":0,"interaction_id":"bench-interaction",
  "start_source_frame":120,"end_source_frame":240,
  "focals":{"A":"s0p1/left_wrist","B":null},
  "manual":{"slot":"B","kind":"environment","source_frame":180,"xy_source_px":[850,510]}
}
```

Use kind moving instead for an unidentified moving feature; A or B can be replaced. There must be exactly one anchor on a sampled frame inside the interval, one null focal ID, and one valid engine endpoint. Coordinates must be inside the original raster. The engine verifies the source file against evidence, decodes the original video with exact sampled ordinals/timestamps/raster, tracks the chosen point forward and backward using checked local optical flow within the interval, and stops on lost evidence or a gap. It never reuses a JPEG preview, invents a stationary world point, or reidentifies an arbitrary feature after failure. Environmental intent does not prove stationarity; a fixed world feature can move on screen with the camera. NMS is projected image separation, not camera-compensated world distance. The manual anchor's native status is manual_anchor, tracked samples use tracked, unavailable samples are unknown; provenance identifies manual_moving or manual_environment. The manual endpoint has no supported body orientation. The other endpoint follows the selected trajectory policy; the original analysis remains unchanged; the new interaction result recomputes its envelope and dependent channels. The consumer owns the selection, manual point and undo history. To undo, reuse the original result or submit the original request (omit focals to rerun automatic recommendation). Do not carry manual selections into another interaction, scene or analysis. Multiple anchors and simultaneous manual endpoints are not supported.

### Secondary orientation: intended semantics versus supported evidence

Lean is inclination along the interaction axis (toward/away from the partner); tilt is inclination perpendicular to that axis, with camera-relative toward/away convention where observable. Lateral Rotation is yaw-like self-rotation about a local vertical axis, not movement of the connecting line, not twist of an individual joint, and not orbital bearing. These are independent channels for each endpoint, separate from separation and its derivative.

The current implementation exposes **provisional projected lean only**, using image raster-up, shoulder/hip midpoints, the lateral direction toward the partner and explicit geometry/continuity checks. It is not gravity-referenced physical lean or a general 3D orientation estimate. Degenerate near-vertical interaction axes, missing torso evidence, inverted torso, same-person focal pairs and a manual endpoint do not establish a supported body orientation. Do not label projected lean as physical tilt or lateral rotation. Planned tilt, physical lean and lateral rotation are unsupported; do not create fictitious 50 values or angle fields.

Projected lean has a fixed reference range, not a per-interaction envelope: −45° maps to 0 (away), 0° to 50 (neutral), +45° to 100 (toward), clipping beyond. Activation magnitude 10°, release 6°, same-sign persistence 0.15 seconds, maximum continuity gap 0.25 seconds. These provisional thresholds suppress small/transient apparent inclination without boosting minor movement to full scale. Native secondary values retain raw_angle_deg when supported. State active_positive/active_negative denotes qualified direction; suppressed means measured but not activated, and neutral means exactly zero measured angle. Both yield 50; unknown yields null, not 50. State changes and evidence discontinuities reset continuity; opposite direction requires its own activation. A/B channels can change independently of separation and each other. Do not invent tilt/lateral rotation reference ranges before those attributes are implemented and validated.

### Gross-motion interoperability and consumer workflow

NMS uses selected focal trajectories, whether automatically recommended or explicitly overridden. The refined default uses independent gross visual displacement internally for center refinement; the ordinary gross velocity result interface is separate. For legacy interpreted velocity requests, discover `gross_motion.interpretation_motion_source` and the advertised supported sources. `gross_visual` captures checked local visual movement independently of anatomical joints; `gross_box` measures displacement of visible box centers. Use either when anatomy-derived motion is unsuitable, with explicit provenance and no automatic fallback. Example:
```json
{"motion_source":"gross_visual","measurements":["relative_velocity"],
 "relationships":["person_person"],"focal_ids":["s0p1","s0p2"],
 "reference":{"frame":"image"}}
```
Send to the ordinary results endpoint without result_type. Gross supports velocity/relative_velocity, person_person in image or environment and person_environment only with environment reference. Environment residual is conditional on accepted camera evidence. Pair vectors are target minus source; for person_environment the velocity is person relative to environment. Units source pixels/s; unknown evidence stays null. Person target/region selection only; no point selections, aliases, transforms or interpolation. Keep geometry and checked sources independently available. Results retain legacy series/sample schema with motion_source provenance.

Recommended integration order: (1) launch and discover capabilities; (2) analyze and load scene, target/region/point and geometry inventory; (3) select a meaningful interval; (4) submit automatic NMS (omit focals), display the recommended endpoints and inspect recommendation status, ambiguity and envelope/coverage; (5) load compact signal plus crossing events, use native view for diagnostics; (6) if evidence is insufficient, inspect selection, choose better-supported focal points or use one scoped manual point where appropriate; (7) retain request and result provenance, let users undo or choose a different interaction, release unused results. Do not silently switch focal or evidence source, assume a person left from missing geometry, or represent an unavailable signal as rest.

### NMS feature intent, consumer decisions and qualitative readiness (December 13, 2026)

This guidance supersedes earlier statements deferring qualitative testing. NMS is a scoped, two-endpoint projected-motion signal, not activity recognition, physical biomechanics, or an instruction to a downstream actuator. It answers how the selected relationship changes through an interaction. Use actual intended media for preliminary qualitative review; this is not final production acceptance.

| Feature | Why it exists | Consumer use |
|---|---|---|
| Scene, interaction scope and evidence ID | Keep comparisons local to a coherent interval and immutable perception snapshot. | Choose exact sampled endpoints within one scene; do not compare normalized ranges across interactions as absolute distances. A consumer interaction ID names the selected scope, not an inferred activity. |
| Scene presence and canonical target IDs | Distinguish known scene participants from currently visible geometry. | Display observed versus presumed/departed states; do not create a new target from a temporarily lost joint or infer that missing geometry means departure. |
| Automatic A/B recommendation | Provide a usable starting relationship without requiring manual setup. | Inspect the selected pair, relationship, role basis, alternatives and ambiguity; user selection takes precedence. Reference A and active B are projected-motion roles, not fixed social or physical roles. |
| Explicit focal selection | Allow the consumer to express intended interaction rather than optimize an arbitrary motion signal. | Select supported target centers or published anatomical regions/points; use the same pair for the scope. |
| One scoped manual point | Permit an environmental or unidentified moving reference when the engine inventory is insufficient. | Seed a source-pixel point on a sampled frame; display tracking loss honestly. Do not persist the point to unrelated interactions or scenes. |
| Source-pixel endpoints and provenance | Enable overlays, connecting lines, and comparison to original evidence. | Draw the actual returned A/B points, not re-derived joint coordinates. Respect source size, axis mapping, unknown positions and refined/manual/automatic provenance. |
| Bounded visual trajectory refinement | Reduce detector jitter while retaining identity and visibility boundaries. | Default visual-refined-v4; compare visual-refined-v3, visual-refined-v2, visual-refined-v1 or raw-v1 only when diagnosing an identical scope and focal choice. Automatic limb veto rejects strongly contradicted static limb evidence, not all unsupported limb evidence. |
| Raw projected separation and normalized 0–100 separation | Preserve measurable image-space distance while providing a relative signal usable across differing movement amplitudes. | Inspect raw distance and envelope first; 0/100 are scoped lower/upper references, not contact/maximum physical extension. Validity is not physical accuracy. |
| Envelope, coverage and continuity | Prevent unsupported or nearly static observations from becoming misleading full-scale motion. | Inspect envelope_status and elapsed-time coverage; preserve nulls, split at continuity breaks, never treat missing samples as rest or interpolate across gaps. A valid envelope is not proof of correct person selection. |
| Native, compact and crossing views | Preserve diagnostic coordinates, efficient playback and traversal timing separately. | Use native for overlays/debugging, compact for bounded reconstruction, crossing events for direction and elapsed traversal timing. Crossing timestamps are estimates within supported segments, not independent observations. |
| Projected lean | Provide a separately normalized, signed torso inclination toward/away from the interaction reference without stretching small angular changes to full scale. | Use the documented fixed range, hysteresis, persistence and state distinctions. Suppressed/neutral is distinct from unknown. Physical lean, perpendicular tilt and lateral rotation remain unsupported; do not manufacture them. |
| Capacity fallback | Bound scoped decoded-video work on longer interactions. | Inspect trajectory.status and limb_veto_status. Center-only capacity mode has reduced evidence and cannot supply automatic scenic tracking; narrow the scope when appropriate. Explicit manual tracking requires decoded capacity. |

**Interpretation order:** verify scene and evidence IDs, inspect the original geometry/presence and selected endpoints, then assess recommendation.status, relationship_ambiguous, role_ambiguous, selected_evidence, coverage, trajectory status and envelope_status. These fields answer different questions. Relationship ambiguity describes competing/weak relationship candidates, not calibrated identity confidence. Role ambiguity describes relative projected speed, not identification accuracy. Inspect native endpoint availability and continuity, especially around occlusion; even an unambiguous recommendation with a valid envelope can be semantically wrong. Do not convert these fields to a fabricated global confidence percentage. Where intended relationship is unclear, allow explicit user selection or a scoped manual reference, and distinguish insufficient evidence from true low motion. Keep any downstream smoothing, mapping or extrapolation explicitly consumer-owned and separate from engine output.

**Earlier quantitative evidence (v2 checkpoint):** standard 6 Hz validation completed 60 actual-engine runs, 30 API checks and 240 legacy checks; v2 qualified 42/48 non-static sequence/encoding combinations and 0/12 static controls. The synthetic long-scope resource test passed all 12 checks (including 1,000-sample scope, 128 MiB RGB capacity fallback, cancellation, changed-source rejection on decoded paths and recovery); actual peak memory and long-video throughput were not measured. Four new untouched Penn mirror MP4s all produced qualifying automatic signals and the annotated actor matched all 156 sampled frames; secondary actors were unverified in two clips. Independent less-truncated overlap tests qualified 4/4, matched 221/240 person observations and both people on 102/120 frames. Extreme overlap can collapse two people into one detection; broader threshold relaxation introduced duplicates and was rejected. The selected-identity audit completed 32 runs and 128 legacy checks; in qualifying v2 person-person results, 441 supported edges had unchanged ordered reference-label assignments, two were unscorable, and none had a scored changed assignment. This is box-label proxy evidence from reused natural and rigid control fixtures, not a proof of physical identity, correct semantic endpoints, or universal accuracy. Ambiguous person-environment fallback can still qualify under severe overlap. Do not score qualification alone as success.

**External service acceptance:** The default independently launched localhost API passed authentication, capability discovery, six actual video analysis/result lifecycles, 24 legacy-source checks, session cleanup and graceful shutdown. Five of six automatic NMS signals qualified at the standard sampling rate; the remaining overlapping-person case had insufficient coverage. Compact overlay reconstruction remained within two source pixels of native output, not physical ground truth. The test used previously acquired fixtures; the actual consuming applications have not yet been validated. See the [external acceptance report](https://github.com/silandril/MotionLab/blob/main/research/results/20261213T062402336613Z-nms-consumer-socket/run.json). Pull current provider and consumer repositories, restart the local API and perform a fresh analysis before qualitative review.

**Preliminary consumer acceptance:** run intended one-person and two-person media, including partial visibility and temporary occlusion. Review source-aligned target overlays and connecting lines, automatic selection and explicit override, motion signal direction/amplitude and traversal timing against visible motion, lean state and unknown intervals, cancellation and resource cleanup. Retain exact profile, policy, scope, selected IDs and any problematic timestamps for reproducible feedback. No requirement to modify consumer code merely because this guide is updated. The production engine and NMS default are unchanged.

### Validation and current limitations

The original raw-policy consumer test yielded eight qualified automatic signals out of 24 using low-quality MPEG-4 re-encoding of cached fixture rasters. Subsequent transport isolation found that this encoding materially degraded detection; lossless decoded-pixel comparisons passed 24/24. The initial visual-refined-v2 production validation used the same 24 cached fixture sequences at two H.264 compression levels (48 actual-engine runs), with 30 API regression checks, nine relationship controls and 192 legacy source checks passed. The revised default qualifies 33/36 non-static sequence/encoding combinations (91.7%) compared with 30/36 under raw-v1, with zero rather than four of 12 static controls falsely qualifying (v1 had one). The broader research comparison retained 43/48 qualifying non-static cases, and 22/22 scorable large labeled joint excursions, while eliminating the observed false static limb signal. Only 22 of 114 eligible tracks could be scored against the strict label proxy; this is not exhaustive sensitivity validation. Combined controlled rigid-motion fidelity on identical candidate-selected endpoints and common matched support reduced mean separation error from 6.75 to 4.18 source pixels at CRF17 and from 11.26 to 4.50 at CRF32. These are controlled, reused fixture results, not proof of semantic relevance or independent natural-motion accuracy. Eight labeled exercise clips also supported bounded visual refinement of anatomical motion, without sacrificing existing tested continuous paired evidence. The production test observed 13,210 refined endpoint samples, 11,418 native and 5,841 compact rows across all result requests; compact reconstruction was checked against the result's own native coordinates, not physical ground truth. Workout annotations cover only a primary actor; unmatched targets are unverified. Semantic focal relevance, missing identity recovery, physical stationarity, automatic interaction segmentation, and physical lean/tilt/lateral rotation remain unresolved or unsupported. Preliminary qualitative consumer testing is now appropriate; see the following feature-intent and readiness guidance. Do not weaken evidence gates or treat unknown as rest. No consumer code change is mandated solely by this guide.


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
