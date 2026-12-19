# MotionLab API — integration and Workbench reference

**Documentation revision: 2026-12-18. Target: API 2.1-preview, engine profile motionfirst-v65, Baseline profile workbench-baseline-v1.**

The protected Baseline, public waveform processing and restricted Workflow Editor are implemented on the MotionLab-Visual development branch. They are not yet a promoted main-branch engine release. This guide is intentionally distributed to consumer repositories in advance of release. Discover the actual installed service's capabilities; do not assume this guide makes preview features available in an older executable. In particular, a 2.0-preview installation defaults to FDAM, not the new Baseline, and may not have the processing/editor endpoints.

Integration is optional. This document does not authorize replacing an existing consumer engine, modifying playback, or adding a mandatory dependency. MotionLab's purpose is to construct a logical, smooth approximation supported by motion data, not recover exact physical position, identify people or guarantee the correct amplitude of real-world motion.

## 1. Choose the integration path

| Need | Entry point | Output |
| --- | --- | --- |
| Analyze a user-selected local video interval | POST /v1/analyses, amplitude Baseline | Job; normalized Workbench Baseline and separately anchored continuous waveform |
| Use established amplitude interpretation | POST /v1/analyses, explicit FDAM or PFDAM | Job; legacy interpretation and its own Baseline |
| Process a waveform from another engine | POST /v1/processing/external-baseline | Synchronous custom workflow; mandatory input and final normalization |
| Use an individual widget or arbitrary allowed widget sequence on samples | POST /v1/processing | Synchronous waveform transformation; no implicit normalization or inversion |
| Provide visual workflow configuration | GET /v1/workflow-editor | Embeddable HTML configuration editor, not an analysis engine |

The public API is the enforcement boundary. A consumer can use its own interface, the supplied editor, or a headless client. All must submit the same validated settings. The internal Dense Motion Inspector Workbench is unrestricted research tooling, not the public editor.

### Terminology

- **Sample:** one timestamped position, not a velocity measurement. Time is in seconds; external input may use its own nonnegative clock.
- **Stroke:** movement from one turning point (peak or valley) to the next, in either direction. A full cycle normally contains two opposite strokes.
- **Raw displacement (px):** signed position accumulated from image motion in pixel-related coordinates, not anatomical/physical position.
- **Normalized Motion Signal (NMS):** interpreted position on a nominal 0–100 scale; 50 is the center. It is dimensionless, not a percentage of confidence or actual movement distance.
- **Episode:** a contiguous coordinate/evidence segment. A change of episode, null sample, or excessive timestamp gap separates runs for local waveform analysis. Episode IDs are not people or scenes.
- **Baseline:** the waveform after the selected baseline-producing pipeline and before final continuity and anchoring in media analysis. It can contain nulls. The new default Baseline is not the same as the legacy FDAM/PFDAM intermediate Baseline.
- **Custom Processing Slot:** ordered sequence of approved waveform widgets. Each enabled widget receives the preceding enabled widget's output; no branching, scripts, plugins or arbitrary executable code.
- **Unknown vs stillness:** null means no supported position. A numeric plateau is not necessarily confirmed stillness; evidence and flags matter.

## 2. Install, start and connect

Use a separately installed MotionLab checkout with its existing LK research environment. From its root on Windows run Launch MotionLab API.bat, or launch the application-owned child process using:

```bat
research\.work\envs\probe-tvl1\Scripts\python.exe -B -m motionlab_api.setup
research\.work\envs\probe-tvl1\Scripts\python.exe -B -m motionlab_api --port 0
```

Setup prepares compatible FastAPI, Uvicorn and PyAV in the isolated local runtime; it does not install the LK environment itself. Run setup successfully before starting the service. The launcher sets local capture and Python environment restrictions. For programmatic startup use the repository as the working directory; drain stdout/stderr and monitor child exit. The service accepts --port (0 selects a free port) and --max-jobs (default 8 retained analyses, positive integer).

The first server stdout line is a JSON handshake, for example (illustrative port/token):

```json
{"port":49152,"api_version":"2.1-preview","engine_profile":"motionfirst-v65","token":"<session-token>"}
```

Connect to http://127.0.0.1:<port>/v1. Every request must carry Authorization: Bearer <session-token>. JSON requests also use Content-Type: application/json. Retry authenticated health briefly while the child is starting; stop on failure/exit. Do not hard-code a port/token or launch a new service for every request. Never put the token in URLs, workflow templates, logs, remote services or untrusted renderer code. Use the application's trusted backend or Electron main/preload IPC to make local HTTP calls. No cross-origin browser integration is assumed. Do not bind this service to a remote network. Paths are local to the provider's machine, not URLs or uploaded media.

### Discover capabilities

GET /v1/health returns status, api_version and engine_profile. GET /v1/capabilities reports supported amplitude modes, defaults, clock, sampling rate, units, outputs, cancellation, progress, job capacity and, in 2.1-preview, baseline_pipeline. GET /v1/processing/schema returns the public widget/parameter schema, defaults and input modes.

Use the live schema to populate controls, not a fixed list from an old release. Before using preview features check for Baseline in amplitudes, baseline_pipeline and a successful processing schema request; check external_baseline_defaults and input_modes for external input support. Confirm Input Normalization in external_baseline_required when relying on that behavior. API version alone is insufficient to distinguish all preview changes. On older providers either disable unsupported controls or explicitly offer the supported FDAM/PFDAM workflow. Never silently change the requested algorithm. The engine profile is informational, not an API compatibility gate.

### Route reference

All paths below are absolute relative to the loopback host.

| Method | Path | Success | Purpose |
| --- | --- | --- | --- |
| GET | /v1/health | 200 | Liveness and identity |
| GET | /v1/capabilities | 200 | Runtime discovery |
| GET | /v1/processing/schema | 200 | Widgets, defaults, types, bounds, workflow modes |
| POST | /v1/processing/validate | 200 | Validate a workflow options object; return replayable options |
| POST | /v1/analyses | 202 | Start media analysis |
| GET | /v1/jobs/{id} | 200 | Poll status, progress, phase, error |
| POST | /v1/jobs/{id}/cancel | 200 | Request cancellation |
| GET | /v1/analyses/{id} | 200 | Completed final waveform and metadata |
| GET | /v1/analyses/{id}/baseline | 200 | Page of Baseline samples |
| GET | /v1/analyses/{id}/motion-evidence | 200 | Page of tracked features and movement arrows |
| GET | /v1/analyses/{id}/diagnostics | 200 | Page of diagnostic details, if requested |
| DELETE | /v1/analyses/{id} | 200 | Release terminal analysis and its RAM |
| POST | /v1/processing/external-baseline | 200 | Process supplied Baseline through protected external workflow |
| POST | /v1/processing | 200 | Independent waveform/widget processing |
| GET | /v1/workflow-editor | 200 (HTML) | Self-contained restricted editor |
| POST | /v1/shutdown | 202 | Stop an application-owned service gracefully |

## 3. Media analysis: input contract and default flow

POST /v1/analyses accepts a JSON object:

```json
{
  "media": "C:/Videos/example.mp4",
  "start_s": 12.5,
  "stop_s": 35.0,
  "waveform_start_position": 100,
  "waveform_start_direction": "down",
  "amplitude": "Baseline",
  "include_diagnostics": false
}
```

| Field | Type / default | Meaning |
| --- | --- | --- |
| media | string, required | Existing local video file path readable by the service |
| start_s | finite number or null; 0 | Start of selected interval on the original media clock |
| stop_s | finite number or null; duration | End of interval; greater than start, within media duration |
| waveform_start_position | number in [0,100]; 100 | Exact starting position of the returned final media waveform, not the Baseline |
| waveform_start_direction | "up" or "down"; "down" | First non-flat final stroke direction; caller chooses, not automatically inferred |
| amplitude | "Baseline", "FDAM", "PFDAM"; "Baseline" in 2.1-preview | Interpretation selection (explicitly request old modes when needed) |
| include_diagnostics | boolean; false | Retain detailed diagnostics at submission |
| camera_compensation | boolean; true | Optional camera correction toggle, also available in Baseline options |
| baseline_options | object; omitted or null uses defaults | Only valid in Baseline mode; see below |

Both interval boundaries are inclusive. At least two sampled original frames are required. Timing uses actual native presentation timestamps (CFR and VFR); the 30 Hz nominal sampling grid selects at most one original frame per slot, with no synthetic source frames. Source duration and timestamps must be known and advancing. Unsupported decode/seek/clock conditions fail rather than invent evidence. No fixed maximum interval duration; RAM and processing time bound practical selections. Analyze only the selected interval; decoder preroll is not evidence. Do not reconstruct timestamps from FPS or sample index. Outward starting directions (0/down or 100/up) are rejected, even for a flat signal.

### Protected Media Baseline pipeline

```text
Motion Acquisition (Invert, default true)
  -> Camera Compensation (optional, default enabled)
  -> Interpolation (required)
  -> Drift Correction (required, iterative) + normalization
  -> Centerline Alignment (optional, enabled) + normalization if enabled
  -> Equalize Amplitudes (optional, enabled) + normalization if enabled
  -> Custom Processing Slot (default empty)
  -> Final Normalization (required)
  -> Waveform Output (unanchored Baseline)
```

The API additionally constructs the separate final media waveform using WaC continuity and start anchoring (section 4). The protected early flow cannot be reordered, deleted, bypassed or configured through the custom slot. The two optional default waveform stages can be bypassed independently; when enabled they always normalize. A disabled stage does not perform either its primary operation or its normalization.

Complete default Baseline options (as returned by discovery/validation; no input_mode field for Media):

```json
{
  "invert": true,
  "camera_compensation": true,
  "centerline_alignment": {
    "enabled": true,
    "settings": {"alignment_strength": 1}
  },
  "equalize_amplitudes": {
    "enabled": true,
    "settings": {"target_percent": 20, "sides": "Both"}
  },
  "custom_processing": []
}
```

Partial objects merge with these defaults. Do not send normalize_output inside either default stage's settings, even true: that field is engine-owned and rejected. Top-level camera_compensation may be used instead of baseline_options.camera_compensation; conflicting values are rejected. Do not send input_mode:"media" inside baseline_options; Media is represented by the absence of that discriminator. Do not submit External Baseline options to the media route.

Example: disable the two default waveform stages, use only your chosen cleanup and amplitude widgets after drift correction:

```json
{
  "media": "C:/Videos/example.mp4",
  "start_s": 12,
  "stop_s": 27,
  "amplitude": "Baseline",
  "baseline_options": {
    "camera_compensation": false,
    "centerline_alignment": {"enabled": false},
    "equalize_amplitudes": {"enabled": false},
    "custom_processing": [
      {"kind": "Optical Cleanup", "settings": {"counterstroke_ratio": 0.35, "duration_ratio": 0.4, "slope_strength": 0.75}},
      {"kind": "Trim Outliers", "settings": {"boundary_tolerance": 5, "normalize_output": true}},
      {"kind": "Equalize Amplitudes", "settings": {"target_percent": 30, "sides": "One", "normalize_output": true}}
    ]
  }
}
```

These are illustrative settings, not a quality guarantee or preset recommendation. Compare against the original waveform and media.

### What the protected widgets do

| Stage | Input | Operation and output | Public controls |
| --- | --- | --- | --- |
| Motion Acquisition | Media, selected interval | Native PTS sampled LK motion, focal motion selection, signed accumulated displacement, zero-displacement holds for eligible unavailable increments. Source evidence remains distinct from waveform positions. | invert (boolean, true); flips raw sign about zero, does not infer visual polarity |
| Camera Compensation | Source acquisition/evidence | Selects compensated acquisition when enabled; image-relative acquisition otherwise. Camera-reference failure can fall back to image-relative increments. Can suppress camera motion, but can also remove desired signal if reference is poor. | camera_compensation (boolean, true) |
| Interpolation | Native acquired motion | Selects the reconstructed raw motion variant, using eligible velocity reconstruction and zero-displacement holds for remaining eligible rejected samples; does not invent motion across unsupported observation gaps. | Required, no public settings |
| Drift Correction | Raw px position | Iterative additive correction of systematic center drift inferred from waveform evidence, not guaranteed removal of real bias; preserves raw scale until mandatory global normalization. | Required; fixed iterative mode (single_pass=0), minimum_drift configuration 1; no public controls |
| Centerline Alignment | NMS after drift | Adjusts local stroke centers toward 50 (see widget reference). | enabled, alignment_strength; normalization locked on |
| Equalize Amplitudes | NMS | Expands complete strokes toward the target extremities (see widget reference). | enabled, target_percent, sides; normalization locked on |
| Final Normalization / Waveform Output | Last enabled stage's output | Global normalization and output pass-through; no new timestamps. | Required, no public settings |

Internal research-only settings such as Drift Correction single_pass (0 iterative, 1 single-pass) and minimum_drift (single-pass threshold) are not public customization parameters. Internal Regionalize establishes statistical boundaries for region-aware operations; it is not available to public workflows.

### FDAM and PFDAM

Explicit FDAM or PFDAM requests retain the established native acquisition and legacy interpretation path: legacy focal-normalized Baseline → Stroke Simplification (SS) → FDAM or PFDAM amplitude interpretation → rhythm reconstruction (RCON) → second stroke simplification (SS2) → Waveform Continuity (WaC) → final anchoring. FDAM expands amplitude using supported stroke frequency; PFDAM additionally uses position-aware bounds. Their amplitude logic is separate from the Workbench Equalize Amplitudes widget. Both retain existing output/provenance; camera_compensation can be toggled. Neither accepts baseline_options or custom widgets on the media request. If desired, take an output waveform and independently process it through an external or independent waveform route; this does not modify the original analysis.

## 4. Media analysis: lifecycle and outputs

POST /v1/analyses responds with a job snapshot (illustrative):

```json
{"id":"<job-id>","status":"queued","phase":"queued","percentage":0.0,"error":null}
```

Analysis ID equals job ID. Poll GET /v1/jobs/{id}; queued, running and cancel_requested are nonterminal; complete, failed and canceled are terminal. Report phase and percentage (0–100) as supplied, not a fabricated time estimate. Cancel with POST /v1/jobs/{id}/cancel and continue polling to terminal. A queued job may cancel immediately. A failed or canceled job has no waveform. On complete, retrieve results, page needed evidence, then DELETE /v1/analyses/{id}. Delete terminal jobs even on failure or cancellation. One acquisition worker, default eight retained jobs. Retained results live in RAM and disappear on shutdown. Synchronous processing requests are separate from this job lifecycle.

### Completed result

GET /v1/analyses/{id} returns:

| Field | Meaning |
| --- | --- |
| id | Analysis/job ID |
| start_s, stop_s, duration_s | Requested effective interval and full media duration, in seconds |
| first_sample_s, last_sample_s | First/last decoded sample endpoints; not absolute frame indices |
| source_fps | Descriptive average source FPS, possibly null |
| sampling_hz, support_hz | Nominal sample grid (30 Hz) and nominal evidence support scale |
| width, height | Source image dimensions in pixels |
| clock | native_presentation_timestamps |
| max_observation_gap_s | Threshold above which observation gap evidence is unknown |
| amplitude | Selected mode |
| waveform | Array of {time_s,value}; final interpreted and anchored NMS |
| anchoring | waveform_start_position, waveform_start_direction, orientation ("inverted"/"unchanged"), flat, compressed_strokes |
| diagnostics_available | Whether detailed diagnostics were retained |
| baseline_profile | Baseline mode only: workbench-baseline-v1 |
| baseline_options | Baseline mode only: validated replayable public options |
| baseline_stages | Baseline mode only: ordered processing notes (drift, default optional stages, custom stages, final normalization); not a full acquisition trace |
| waveform_continuity_filled_samples | Baseline mode only: count of samples filled by WaC for the final waveform |

There are two intentionally different waveform outputs:

1. GET /v1/analyses/{id}/baseline returns the unanchored Baseline, as pages of {time_s,value}. In Baseline mode this is the exact protected Workbench pipeline output after final normalization. Unknown samples remain null. No final anchoring, gap filling or additional amplitude interpretation is applied to this output.
2. GET /v1/analyses/{id} returns waveform, a continuous interpreted NMS result. WaC linearly connects eligible missing samples with neutral 50 at unknown leading/trailing ends, and connects sections across episode transitions. Entirely unknown input can yield a neutral flat interpreted result. This is a construction, not newly observed motion. The anchoring step then orients the first non-flat stroke according to requested direction, places the first sample at the requested position and proportionally compresses strokes only as needed to fit 0–100. Flat output remains at the requested start. It can therefore change orientation and amplitude after Baseline normalization. Do not treat final waveform as identical to the Workbench Baseline or renormalize it blindly if its start position is important.

For waveform charts, use actual time_s values. To convert to an application-specific millisecond clock, apply the intended rounding policy to time_s * 1000; preserve order and original media offset. If the application uses clip-relative time, subtract the intended clip start explicitly. Do not accidentally shift the data twice.

### Pagination

Baseline and motion-evidence endpoints return {items,total,next_cursor}. Default cursor=0 and limit=200; valid limit 1–1000. Follow next_cursor until null. The diagnostics endpoint uses the same cursor/limit and returns samples, crops, interpretation_samples, total, next_cursor. Its first page also includes normalization_groups and interpretation_summary. Baseline-mode interpretation_samples may be empty objects and normalization_groups empty; do not assume the older FDAM diagnostic structure. Stage notes are human-oriented descriptions rather than stable machine-readable quality scores.

### Motion evidence

GET /v1/analyses/{id}/motion-evidence returns per-pair records.

| Field | Meaning |
| --- | --- |
| time_s, dt_s | Original first-frame time and actual elapsed source time to second frame |
| camera_known | Accepted camera estimate or explicit identity when compensation disabled |
| motion_valid | Pair eligible for measurement; not proof that motion was selected |
| motion_reference | camera_compensated, image_relative_fallback, image_relative, or unobserved |
| discontinuity | null, observation_gap, or visual_discontinuity |
| observation_gap | True for a long unobserved interval; no measured motion or stillness |
| features | Selected LK contributors; x/y first-frame and end_x/end_y second-frame coordinates in original source pixels |
| arrows | Eligible residual movement vectors; x/y first-frame origin, vx/vy velocities in source pixels/second |

Coordinates are source pixels, x right and y down. Draw an arrow from (x,y) to (x+vx*T,y+vy*T), choosing a display time multiplier T such as 0.12 s. Scale the original source coordinates consistently to the displayed image (including crop/letterbox). Arrows can include non-selected residuals; feature dots represent selected motion support, not anatomical landmarks or persistent identities. With camera correction enabled, velocity is camera-residual when available; fallback is image-relative and may contain camera motion. Recovery need not start a new episode. Discontinuities carry no measured displacement; the visual guard is conservative and not a full scene detector. Empty features/arrows do not establish stillness. The Baseline may contain nulls at gaps; any final continuity fill must not be represented as measured evidence.

### End-to-end Python example (standard library)

Run against a started local service; insert its handshake values securely. The polling loop is illustrative; in a GUI use a worker/async mechanism, implement cancellation and make a bounded application timeout policy.

```python
import json
import time
from urllib.request import Request, urlopen
from urllib.error import HTTPError

port = 49152          # use the actual handshake
token = "<session-token>"
base = f"http://127.0.0.1:{port}/v1"

def call(method, path, body=None):
    data = None if body is None else json.dumps(body).encode("utf-8")
    req = Request(base + path, data=data, method=method,
                  headers={"Authorization": "Bearer " + token,
                           "Content-Type": "application/json"})
    try:
        with urlopen(req, timeout=30) as response:
            return json.load(response)
    except HTTPError as exc:
        detail = exc.read().decode("utf-8", errors="replace")
        raise RuntimeError(f"HTTP {exc.code}: {detail}") from exc

def collect(analysis_id, suffix):
    cursor = 0
    items = []
    while cursor is not None:
        page = call("GET", f"/analyses/{analysis_id}/{suffix}?cursor={cursor}&limit=1000")
        items.extend(page["items"])
        cursor = page["next_cursor"]
    return items

def wait_for_terminal(analysis_id):
    while True:
        job = call("GET", f"/jobs/{analysis_id}")
        print(job["phase"], job["percentage"])
        if job["status"] in ("complete", "failed", "canceled"):
            return job
        time.sleep(0.25)

health = call("GET", "/health")
caps = call("GET", "/capabilities")
if "Baseline" not in caps["amplitudes"] or "baseline_pipeline" not in caps:
    raise RuntimeError("Installed provider lacks the requested Workbench Baseline")

options = call("POST", "/processing/validate", {
    "camera_compensation": True,
    "custom_processing": [{"kind": "Linearization",
                           "settings": {"normalize_output": False}}]
})
job = call("POST", "/analyses", {
    "media": "C:/Videos/example.mp4", "start_s": 12.5, "stop_s": 35.0,
    "amplitude": "Baseline", "baseline_options": options,
    "waveform_start_position": 100, "waveform_start_direction": "down"
})
analysis_id = job["id"]
terminal = False
try:
    job = wait_for_terminal(analysis_id)
    terminal = True
    if job["status"] != "complete":
        raise RuntimeError(job["error"] or job["status"])
    result = call("GET", f"/analyses/{analysis_id}")
    baseline = collect(analysis_id, "baseline")
    evidence = collect(analysis_id, "motion-evidence")
    # Render/use result["waveform"], baseline and evidence independently.
except KeyboardInterrupt:
    call("POST", f"/jobs/{analysis_id}/cancel")
    wait_for_terminal(analysis_id)
    terminal = True
    raise
finally:
    if terminal:
        call("DELETE", f"/analyses/{analysis_id}")
```

If a transport failure leaves an active job, retain its ID and recover status/cancel when connected; do not lose the handle. Only the owner of the service should call POST /v1/shutdown once all its consumers are finished. Treat the handshake and errors as local data.

## 5. External Baseline and independent waveform input

### Common waveform object

Both synchronous routes accept a waveform object:

```json
{
  "unit": "NMS",
  "max_gap_s": 0.35,
  "samples": [
    {"time_s": 12.0, "value": 20, "episode": 0},
    {"time_s": 12.1, "value": 80, "episode": 0},
    {"time_s": 12.2, "value": null, "episode": 0},
    {"time_s": 12.3, "value": 35, "episode": 1, "protected": true, "stillness": true}
  ]
}
```

| Field | Type / default | Meaning |
| --- | --- | --- |
| unit | "NMS" or "px"; "NMS" | Units of supplied values; px means raw displacement; NMS means normalized coordinate convention, not a validation clamp |
| max_gap_s | finite positive number; 0.35 | Split local processing runs when sample spacing exceeds this time |
| samples | array, required; 1–100000 entries | Ordered positions (not velocities, strokes or frame indices) |
| sample.time_s | finite number >=0, required | Strictly increasing seconds; duplicates and nonadvancing times rejected |
| sample.value | finite number or null, required | Position; null explicitly unknown. Do not use NaN, infinity or a fabricated zero |
| sample.episode | nonnegative integer; 0 | Coordinate/evidence run identifier; changed IDs split local analysis |
| sample.protected | boolean; false | Exclude from protection-aware shape operations (particularly Linearization) |
| sample.stillness | boolean; false | Caller-confirmed genuine stillness; used by Optical Cleanup as its protection mask |

Metadata is preserved in returned waveform samples. These flags are not blanket immutable-value guarantees: global normalization, inversion, alignment and amplitude operations can change numeric values. In the public parser a stillness mask is always constructed, so use stillness:true for true holds you wish Optical Cleanup to respect; protected:true by itself is not sufficient for that widget. All flags and episode fields are emitted in the response even if omitted in the request. Unknown samples remain null. Local processing does not infer new samples, change timestamps, or generate media evidence. There is no per-widget intermediate waveform in the public response; issue separate independent calls if you need to inspect each intermediate output. The sample-count and stage-count limits apply to supplied synchronous waveforms/workflow sequences; they are not a media duration limit.

### External Baseline — normalized custom workflow

```text
External Baseline (Invert, default false)
  -> Input Normalization (mandatory global 0–100)
  -> Custom Processing Slot (default empty)
  -> Final Normalization (mandatory global 0–100)
  -> Waveform Output
```

This path deliberately bypasses Motion Acquisition, Camera Compensation, Interpolation, Drift Correction and the two default Centerline/Equalize stages. The latter two are still available when explicitly inserted in the custom slot. No media path, media settings, protected-stage settings, automatic anchoring or WaC gap filling are accepted/applied. Use this path when a consumer already has a baseline or waveform from its own engine. The first custom widget always receives normalized NMS, regardless of supplied unit; intermediate widgets can change range, and the final normalization reestablishes it.

POST /v1/processing/external-baseline:

```json
{
  "waveform": {
    "unit": "px",
    "samples": [
      {"time_s": 0, "value": -10},
      {"time_s": 0.1, "value": 0},
      {"time_s": 0.2, "value": 20},
      {"time_s": 0.3, "value": null}
    ]
  },
  "baseline_options": {
    "input_mode": "external_baseline",
    "invert": true,
    "custom_processing": []
  }
}
```

The output known values are approximately [100,66.6667,0,null] in this empty-slot example. The response has waveform (unit:"NMS", max_gap_s, samples), stages (External Baseline, Input Normalization, each configured custom stage, Final Normalization), and baseline_options (replayable validated external configuration). Inversion happens before input normalization: px becomes -value, NMS becomes 100-value. Defaults: invert false, empty custom_processing; the external route itself permits baseline_options omitted. Include input_mode:"external_baseline" in saved/validated options to identify the external mode. Both mandatory normalization operations run even when the slot is empty. Flat known values map to 50, all unknown input remains null; no artificial oscillation or fill is created.

### Independent widget processing

POST /v1/processing has only waveform and custom_processing fields. It accepts the same five public widgets and allows one, many or zero stages. It performs exactly the enabled widget operations with their settings. There is no automatic inversion, input normalization, final normalization, WaC, anchoring or media acquisition. Use it for step-by-step inspection, preserving raw units when appropriate, or isolated operations. Example:

```json
{
  "waveform": {
    "unit": "NMS",
    "samples": [
      {"time_s": 0, "value": 20},
      {"time_s": 0.1, "value": 35},
      {"time_s": 0.2, "value": 90}
    ]
  },
  "custom_processing": [
    {"kind": "Linearization", "settings": {"normalize_output": false}}
  ]
}
```

Illustrative output (linearizes the monotonic stroke at equal time spacing):

```json
{
  "waveform": {
    "unit": "NMS",
    "max_gap_s": 0.35,
    "samples": [
      {"time_s": 0, "value": 20, "episode": 0, "protected": false, "stillness": false},
      {"time_s": 0.1, "value": 55, "episode": 0, "protected": false, "stillness": false},
      {"time_s": 0.2, "value": 90, "episode": 0, "protected": false, "stillness": false}
    ]
  },
  "stages": [{"kind": "Linearization", "enabled": true, "note": "Independent stroke operation"}]
}
```

An empty slot is a pass-through in independent processing. The output unit remains the input unit unless a widget explicitly normalizes, then NMS. NMS values may exceed the nominal range after an adjustment without normalization. Do not treat a successful independent response as a guaranteed bounded final script. These synchronous routes do not create retained analysis IDs or support the media job progress/cancel endpoints; allow adequate request time and avoid large operations on the UI thread.

## 6. Custom Processing Slot — public widget reference

All public widgets consume and return a timestamped waveform, retaining sample count, time, episode and flags. Custom stages are evaluated left-to-right (top-to-bottom in the editor). Maximum 64 entries including disabled entries. Exact widget names and setting keys are case-sensitive; no aliases, legacy strength field, arbitrary code, Regionalize or acquisition widgets. A custom entry is:

```json
{
  "kind": "Centerline Alignment",
  "enabled": true,
  "settings": {"alignment_strength": 0.5, "normalize_output": true}
}
```

kind required; enabled defaults true; settings defaults to the widget's own defaults. Partial settings merge with those defaults. A disabled widget is a true pass-through: normalization is also bypassed, but configuration is still validated. Widgets can be repeated; each instance has independent settings. Each stage returns a note (e.g., counts or a no-change explanation); this is informational, not a confidence measurement. Insufficient turns, poor support, flat data, boundary conditions or conservative safety rules may produce no change even with aggressive settings. Widget settings govern heuristics and are not guarantees of correction. Larger amplitudes can represent artificial motion; tune against the source and preserve timing.

### Shared setting: Normalize Output

| Key | Type / range | Default |
| --- | --- | --- |
| normalize_output | boolean | false for all custom widgets |

After the widget's primary operation, globally map the minimum supported value to 0 and maximum to 100, using 100 × (value - minimum) / (maximum - minimum). Constant known data becomes 50; nulls stay null. Output becomes NMS. Normalization preserves time and relative ordering but changes the numeric scale/amplitude of the entire known waveform; even a no-change primary operation can have a normalized output. Do not confuse it with clipping, smoothing, anchoring to a desired start, or fixing drift. Normalization may make an isolated outlier dominate the apparent scale of the rest of the waveform. Trim outliers before normalization if the data warrants it. Global normalization includes all known runs; the public API does not expose Regionalize. Protected Media normalization after Drift and enabled default Centerline/Equalize, External input normalization and both workflows' final normalization are locked, not custom parameters.

### Centerline Alignment

**Purpose:** remove visual center offset so comparable oscillations sit around a common center rather than drifting above or below it. Estimate local centers from neighboring confirmed peak/valley stroke midpoints using a median; interpolate offsets through a supported run. Does not require explicit regions, and is not the raw additive Drift Correction widget.

| UI label | API setting | Type / range | Custom default | Effect |
| --- | --- | --- | --- | --- |
| Alignment strength | alignment_strength | number 0–1 | 1 | 0 = no alignment; 0.5 = half of estimated correction; 1 = full estimated center correction |
| Normalize Output | normalize_output | boolean | false | Rescale after alignment |

Input: raw px or NMS; for NMS target center is 50, for raw target is the median of estimated centers across eligible runs. Output: adjusted positions, same unit unless normalized. Stroke lengths are not explicitly equalized; offsets can change adjacent stroke geometry, especially at transitions. If insufficient turning points, no eligible alignment. May move numeric holds, so do not assume the protection flag locks their absolute position. Example: strength 0.5 for a gradual adjustment; inspect center transitions. Default Media instance strength 1 and normalization on.

### Optical Cleanup

**Purpose:** repair visually implausible small reversals/notches, embedded counterstrokes or clusters of minor reversals and irregular velocity shelves within larger motion. Uses relative neighboring stroke amplitude/duration and local slope evidence, not a video classifier or AI vision model. Preserves verified stillness via its mask and splits at unknowns, episode boundaries and excessive gaps.

| UI label | API setting | Type / range | Default | Effect |
| --- | --- | --- | --- | --- |
| Relative amplitude | counterstroke_ratio | number 0–1 | 0.45 | Maximum eligible defect amplitude relative to neighboring motion scale; increasing admits larger counterstrokes |
| Relative duration | duration_ratio | number 0–1 | 0.5 | Maximum eligible defect duration relative to surrounding motion duration; also gates short-shelf repair |
| Slope repair strength | slope_strength | number 0–1 | 1 | Blend of fitted intra-stroke slope repair; 0 leaves slope repair off but reversal cleanup can still operate |
| Normalize Output | normalize_output | boolean | false | Rescale after cleanup |

If either counterstroke_ratio or duration_ratio is zero the primary cleanup is disabled, including shelf repair. Higher amplitude and duration thresholds are more permissive; 1/1/1 is the most permissive setting combination, not a guarantee all defects are removed. Slope repair runs before reversal cleanup and uses local velocity evidence; its strength is not a global smoothing factor. Input raw or NMS; output repaired values in same unit unless normalized, with edit/sample counts. Confirmed stillness is protected by stillness flags; artificial holds may be eligible context. Over-aggressive cleanup can remove a genuine short counterstroke. Use conservatively and compare before/after.

### Linearization

**Purpose:** change the shape within each existing monotonic stroke into straight time-linear segments, preserving endpoints and even one-step reversals. This is useful when curving/shelf shape is undesirable but existing turning points should survive. It is not interpolation across unknown samples, resampling, stroke removal or amplitude equalization.

| UI label | API setting | Type / range | Default | Effect |
| --- | --- | --- | --- | --- |
| Normalize Output | normalize_output | boolean | false | Rescale after linearization |

No strength or smoothness parameter. Input raw or NMS; output same timestamps and turning points/plateau anchors within eligible runs, with intermediate values calculated according to actual time between adjacent anchors. Protection-aware operation respects protected samples as run breaks. Flat segments retained; runs with too few samples unchanged. Straight segments create constant velocity within each segment, but can have sharp turning points. Use Optical Cleanup first if a small reversal should be eliminated, rather than expecting Linearization to remove it.

### Equalize Amplitudes

**Purpose:** proportionately expand stroke amplitudes until a requested fraction of eligible complete strokes reaches their selected range extremities. A stroke is one directed movement between dominant turning points; rising and falling strokes count individually. The detector may ignore small notches for counting without deleting their waveform samples. It is not a median-amplitude equalizer or global gain slider.

| UI label | API setting | Type / range | Custom default | Effect |
| --- | --- | --- | --- | --- |
| Full-Range Strokes (%) | target_percent | number 0–100 | 100 | Requested percentage of eligible complete strokes that reach the required boundaries; 0 leaves primary waveform unchanged |
| Sides | sides | "One" or "Both" | "One" | One: grow symmetrically until either endpoint reaches its boundary; Both: continue the remaining side toward its boundary |
| Normalize Output | normalize_output | boolean | false | Rescale after expansion |

For NMS the target boundaries are 0 and 100; for raw input they are the current global minimum and maximum. A One stroke counts when at least one endpoint reaches its boundary, a Both stroke when both endpoints do. The common growth factor targets ceil(percent × eligible count / 100) strokes, rather than independently stretching every stroke to that percentage of amplitude. Shared turning points are reconciled between neighboring strokes, so even One can gain additional movement from adjacent strokes. Incomplete leading/trailing strokes are not counted as complete strokes; they may be adjusted to connect to changed anchors. The algorithm maps original intermediate values between shared anchors, tries to preserve flats and movement direction, and can abstain on unsafe geometry. Actual percentage may exceed target (ties) or fall short; read the stage note, e.g. "8/10 strokes (80%)" or "target unmet". A small target does not mean multiply all amplitudes by a small factor. The built-in Media instance defaults to target_percent 20, sides Both, normalization on; a newly added custom instance has 100, One, normalization off. These intentionally differ. Previous legacy strength is not accepted by the public API.

### Trim Outliers

**Purpose:** reduce disproportionately large excursions that dominate the global scale and suppress other strokes after normalization. Includes contextual interior extreme reduction and boundary lobe reconciliation; evaluates incomplete leading/trailing lobes using one-sided neighboring evidence when available. Despite its name, it does not trim time from the waveform or delete samples.

| UI label | API setting | Type / range | Default | Effect |
| --- | --- | --- | --- | --- |
| Boundary tolerance | boundary_tolerance | number 0–49.9 | 0 | Allowance in percentage points of waveform span for boundary outlier assessment and correction; larger values generally tolerate more excess at run edges |
| Normalize Output | normalize_output | boolean | false | Rescale after reduction |

Input raw or NMS; output selectively reduced amplitude, retaining timestamps. The boundary detector compares local same-side extrema against typical neighboring excursions and robust variability; 0 still requires evidence of excess, not unconditional trimming. Interior selective-extreme logic uses its own fixed rules; boundary_tolerance is not a global outlier strength, percentile cutoff or duration. No region selection required. Too few neighbors, valid long excursions, or preservation rules may prevent correction; first/last strokes can be eligible but are not guaranteed edits. For raw values, temporary internal projections support the detector, with corrections mapped back to raw units. Normalizing afterward may help other cycles reach more of the output range.

### Suggested workflows for common problems (examples, not automatic prescriptions)

| Observed issue | Try | Caution |
| --- | --- | --- |
| Offset oscillation after raw drift correction | Centerline Alignment | Can change transition geometry |
| Isolated spike suppresses most amplitudes | Trim Outliers → Normalize Output | A genuine large movement should not be reduced merely because it is rare |
| Small unwanted reverse motion within a stroke | Optical Cleanup → Linearization | Linearization alone retains reversals |
| Curved stroke should be straight | Linearization | Preserves turn count, not necessarily velocity shape |
| Many small strokes fail to reach desired range | Equalize Amplitudes, adjust target_percent and sides | Can introduce artificial amplitude; check actual target count |
| Compare raw vs corrected without changing scale | Independent processing, normalize_output:false | Intermediate NMS may be outside 0–100 |

Workflow order matters. Trimming before expansion often prevents a few extremes from controlling the result, while expanding before trimming may change what is identified as an outlier. Use successive independent calls for intermediate plots, not undocumented internal endpoints. No public widget claims to recreate missing source motion.

## 7. Discovery, workflow configuration and templates

GET /v1/processing/schema returns a JSON object with profile, widgets (kind and parameters), defaults (Media), input_modes (media, external_baseline), external_baseline_defaults, required, external_baseline_required, max_stages and max_samples. Each parameter has key, label, default, type (boolean, number, choice), minimum/maximum for numbers and choices for enumerations. required lists fixed Media stages; it is not the complete ordered graph. The Media and External sections above define protected order.

POST /v1/processing/validate accepts the bare baseline_options object, not a wrapper or waveform. It returns default-filled, validated, replayable settings. For Media omit input_mode. For External include input_mode:"external_baseline". Validation rejects unknown fields, protected parameters, unsupported widget kinds (even disabled), incorrect booleans, numeric strings, nonfinite values, out-of-range numbers and excess stages. Validation does not run motion or inspect waveform quality. Validate every imported/edited workflow before submitting; do not assume a client editor enforces everything.

Example portable external workflow template (configuration only):

```json
{
  "input_mode": "external_baseline",
  "invert": false,
  "custom_processing": [
    {"kind": "Optical Cleanup", "enabled": true,
     "settings": {"counterstroke_ratio": 0.45, "duration_ratio": 0.5, "slope_strength": 1, "normalize_output": false}},
    {"kind": "Linearization", "enabled": true, "settings": {"normalize_output": true}},
    {"kind": "Equalize Amplitudes", "enabled": false,
     "settings": {"target_percent": 25, "sides": "Both", "normalize_output": true}}
  ]
}
```

Store the validated object alongside consumer-owned presets. The public editor template is not the internal Workbench graph template (no nodes, IDs, links or layout coordinates). Do not directly send internal v2 graph JSON; translate approved public stages and settings only. Keep provider compatibility metadata in your own surrounding storage, not extra fields in baseline_options. Templates contain settings, not media, waveform samples, tokens or analysis results. The owner of the consumer saves outputs and selection metadata separately.

## 8. Embeddable Workflow Editor

### What is exposed

The editor is a self-contained HTML document with embedded widget schema, controls and CSS/JS. It assembles configuration, not data. It has no playback, waveform rendering, evidence arrows, diagnostic inspector, file-path/media selector, analysis progress or access to the local service token. The consumer supplies those capabilities. It does not execute the engine when Apply is clicked; Apply hands configuration to the host, which validates and submits it.

User-facing controls:

- Input mode: Media or External Baseline. Media shows protected acquisition, optional Camera, optional default Centerline/Equalize and custom slot. External shows only supplied input with Invert, locked Input Normalization, custom slot, locked Final Normalization and Waveform Output.
- Invert: defaults on for Media and off for External; independent saved values per mode in the editor session.
- Available widgets: click or drag an approved widget into the custom slot. Ordered cards represent a single connected chain; move via drag or Up/Down; repeat widgets and delete individual instances.
- Enabled: toggles optional/default or custom stage as allowed. Required stages have no bypass controls. Each custom widget exposes its settings and Normalize Output.
- Reset defaults: resets active mode. Switching modes carries the current custom sequence and remembers the other mode's input-specific settings. It does not silently add the default Media stages to External.
- Save workflow / Load workflow: JSON settings import/export; no video or waveform contents. Editor input file limit 262144 bytes. Server-side validation still required. Save is a host-browser download; enable downloads only if appropriate.
- Apply workflow: emits a settings payload, not a waveform or success notification.

### Secure embedding pattern

1. Start or connect to the local provider through the trusted application backend. Fetch GET /v1/workflow-editor with the bearer token. Response is HTML, not JSON, with Cache-Control:no-store.
2. Mount the returned document in a sandboxed iframe using srcdoc (allow-scripts; optionally allow-downloads) or an isolated WebView. Do not pass tokens into it. Avoid allow-same-origin in the sandboxed srcdoc pattern; it is not required.
3. Verify message source is your owned frame/window. On Apply, validate configuration through the trusted backend; dispatch according to input mode. Media uses POST /v1/analyses with a host-selected media path/interval. External uses POST /v1/processing/external-baseline with a host-supplied waveform. Always enforce validation server-side.
4. Render waveform, progress, errors and evidence in the host UI. Provide cancel for media jobs and release results when done.

The editor uses parent postMessage because sandboxed srcdoc has an opaque origin. Message schema:

```json
{
  "type": "motionlab.workflow.apply",
  "baseline_options": {"input_mode": "external_baseline", "invert": false, "custom_processing": []}
}
```

To load an existing configuration, send the reverse message after the frame is ready:

```json
{
  "type": "motionlab.workflow.load",
  "baseline_options": {"input_mode": "external_baseline", "invert": true, "custom_processing": []}
}
```

Media messages use the same type and options envelope without input_mode. The same-document WebView interface also exposes window.MotionLabWorkflow.get(), window.MotionLabWorkflow.load(options), and CustomEvent "motionlab-workflow-apply" with the options object in detail. Choose one message/event mechanism to avoid duplicate submissions.

Illustrative renderer integration using an application-provided trusted IPC/backend adapter (host methods below are example application functions, not MotionLab API endpoints):

```javascript
// host.getEditorHtml(): authenticated local GET through the trusted backend.
// host.validate(options): POST /v1/processing/validate.
// host.submitMedia(options): POST /v1/analyses with host-selected media inputs.
// host.processExternal(options): POST /v1/processing/external-baseline with host waveform.
// These methods are implemented by the consumer; do not expose an arbitrary HTTP proxy.
const frame = document.createElement("iframe");
frame.setAttribute("sandbox", "allow-scripts allow-downloads");
frame.title = "MotionLab Workflow Editor";
const html = await host.getEditorHtml();
let busy = false;

async function onMessage(event) {
  if (event.source !== frame.contentWindow) return;
  if (event.data?.type !== "motionlab.workflow.apply" || busy) return;
  busy = true;
  try {
    const options = await host.validate(event.data.baseline_options);
    if (options.input_mode === "external_baseline") {
      const result = await host.processExternal(options);
      showWaveform(result.waveform);
    } else {
      const job = await host.submitMedia(options);
      monitorAnalysis(job.id); // poll, cancel, fetch results, release terminal job
    }
  } catch (error) {
    showError(error);
  } finally {
    busy = false;
  }
}
window.addEventListener("message", onMessage);
frame.addEventListener("load", () => {
  // Optional: load validated saved configuration into this owned frame.
  if (savedOptions) frame.contentWindow.postMessage(
    {type: "motionlab.workflow.load", baseline_options: savedOptions}, "*");
}, {once: true});
frame.srcdoc = html;
document.getElementById("workflow-container").append(frame);
// On unmount: remove listener and frame; keep ownership of any running job.
```

In an actual application, supply savedOptions (or null), host, showWaveform, monitorAnalysis and showError. The wildcard target is limited to the owned opaque-origin iframe and non-secret configuration only. Verify source and message type, use appropriate application CSP and context isolation, do not trust unrelated windows, do not expose privileged IPC or the bearer token to the iframe. The server validates options even when no editor is used.

## 9. Error handling and production boundaries

| Status | Typical meaning / response |
| --- | --- |
| 400 | Invalid inputs or protected fields; usually error.code and error.message. Correct request, not automatic retry. |
| 401 | Token invalid/missing; reconnect using current owned service handshake. |
| 404 | Unknown analysis, diagnostics not requested, or unavailable endpoint on an older provider. |
| 409 | Result unfinished, active analysis cannot be deleted, or shutdown not available in embedded test app. |
| 422 | Invalid JSON/body type or typed query input (framework validation). |
| 429 | Retained media-job capacity reached; release terminal analyses before retrying. |
| 503 | Service shutting down; don't submit another job. |
| 500 / transport failure | Unexpected processing or connection problem; inspect safe logs and live job state. Do not fabricate output. |

Errors can use either error.code/message or HTTP detail; failed media jobs return error in their status snapshot (INVALID_INPUT or PROCESSING_FAILED). Media bounds involving decoded duration may fail in the worker after submission. The processing endpoints are synchronous and have no retained job ID or cancellation endpoint. Treat a client timeout as uncertain completion of a request, not proof of cancellation. Avoid flooding service with repeated submissions.

No persistent analysis cache, paid services, model download or external media upload in this API. No supported old session, scene, relationship, interaction, person/anatomical identification, automatic polarity, old correction endpoints or legacy semantic-engine launch flags. Do not call retired interfaces or depend on private Python modules; the public routes and schema are the integration contract.

### Validation and migration

Native PTS acquisition, legacy FDAM/PFDAM, lifecycle/socket and rendered/headless integration passed earlier synthetic CFR/VFR regression tests. This does not establish natural-media accuracy. The new protected Baseline, external normalization, public widget API and editor are implemented preview features; isolated editor/configuration checks were performed, full native-engine/HTTP/interactive GUI acceptance remains pending. Do not conflate older engine tests with acceptance of the new pipeline. In the provider's LK environment with HTTP dependencies available, run python -m unittest research.test_motionfirst_public_pipeline research.test_motionlab_workbench and the lifecycle/socket regression probes, then qualitative Inspector and embedded-editor smoke tests.

Consumer acceptance checklist:
1. Start/stop owned provider, verify token and advertised features; confirm old-provider fallback without a silent algorithm change.
2. Submit a short local CFR/VFR interval, check progress and cancellation, validate media timestamps, Baseline vs anchored output, source-pixel overlay and pagination; delete terminal jobs.
3. Test both external inversion states, raw/NMS inputs, flat/unknown data, protected normalization before and after the custom slot, rejected forbidden widgets/fields, and repeated/disabled stages.
4. Load/save a template, switch editor modes, verify Apply routes correctly, check rejection of invalid configuration and unavailable service, confirm no token or media leaks.
5. Qualitatively compare waveform and source motion; do not promote a default or replace a consumer engine until the desired behavior has been demonstrated.

Provider-specific historical design and test checkpoints remain in the supplied MotionLab checkout (MotionFirst-API-Contract.md, research/motionlab-workbench.md and prior Git revisions). This guide supersedes earlier functional-alpha integration instructions; historical semantic documentation is not a supported runtime contract.


## Repository-specific guidance — GoblinScript

Keep any future MotionLab adapter optional and independent of the existing inference and bundle path. A separately supplied compatible MotionLab installation and its local documentation are prerequisites. An existing generated waveform may be submitted explicitly to the external or independent processing route without replacing inference. Do not change the existing workflow or bundle contract solely because this document exists. This public repository does not distribute MotionLab or identify private source locations. This documentation update does not implement an adapter.
