# Global FX (reverb first) — fork implementation plan

This document describes a **fork-only** effort. It is **not** part of upstream picoTracker documentation. Keep it updated in your fork branch; do not assume maintainers of the parent project will adopt these changes.

**Related references**

- First DSP target: [boochow/freeverb-logue](https://github.com/boochow/freeverb-logue) (portable `revmodel` / comb / allpass; replace Korg `userrevfx` glue).
- Upstream constraints worth re-reading before merging anything upstream: `docs/DEV.md` (Remote UI, project format, UI/keymap rules).

---

## 1. Goals

1. Add **plumbing** for **global send/return FX** on **picoTracker Advance** (STM32H7): one **shared FX return bus** fed by per-channel sends, mixed back after the dry master path.
2. Ship **one concrete algorithm first** (Freeverb-class reverb) to validate CPU, SDRAM, and UI.
3. Structure code and data so **alternate reverbs** or **other FX** (e.g. **delay**) can reuse the same plumbing without rewriting the mixer.
4. Provide a **device-level** screen for **whatever global FX is active** (algorithm-specific parameters + bypass + master wet/dry where applicable).
5. Provide **per-song-channel send** levels to the **global FX return** (0–100%), persisted **with the project**, consistent with **channel volume**.

**Semantics:** dry path level unchanged; **FX input** = Σ **(per-bus stereo) × send**; **master** = dry sum + **wet return** (after the active processor(s)), scaled by global controls.

---

## 2. Extensible architecture (algorithms vs plumbing)

Treat **routing** and **DSP** as separate layers. The first implementation should invest in the **routing layer** so later work is mostly new **processor modules** + **parameter schemas** + **UI screens**.

### 2.1 Plumbing (stable API — change rarely)

| Piece | Responsibility |
|--------|------------------|
| **Send tap** | Extended **master** `AudioMixer::Render` (or equivalent) in **one pass**: accumulate dry mix **and** **FX send buffer** (stereo) from each bus. |
| **GlobalFXEngine** (name TBD) | Owns **float** (or fixed) staging buffers sized for `MAX_SAMPLE_COUNT`; runs **after** dry master render, **before** `clipToMix()`. |
| **IMasterFXProcessor** | Small interface, e.g. `void Process(const float *inLR, float *wetOutLR, int frames)` or in-place with explicit dry/wet mix **outside** the object so the engine controls loudness policy. |
| **Bypass** | Engine-level: if bypass, copy dry only or skip processor. |

Algorithms **do not** talk to `MixerService` directly; they only see **one stereo stream** (the send sum) and output **wet** (or wet+dry if you prefer a different contract — pick one and document it).

### 2.2 Algorithms (swap often)

| Piece | Responsibility |
|--------|------------------|
| **FreeverbReverb** | Implements `IMasterFXProcessor`; owns static SDRAM delay lines (from `buffers.h` pattern). |
| **Future: OtherReverb** | Same interface; different `tuning.h` / topology. |
| **Future: StereoDelay** | Same interface: delay is also **delay-line + feedback**; may share SDRAM allocator helper. |
| **Registry / factory** | `GlobalFXEngine` selects implementation by **algorithm ID** (enum). Only **one** processor in the **first** milestone; the enum still leaves room for **AlgorithmNone**, **AlgorithmFreeverb**, **AlgorithmSimpleDelay**, etc. |

### 2.3 Algorithm selection (Config)

- Add **VarGlobalFXType** (or `VarMasterFXAlgorithm`): enum stored in **Config** — e.g. **Off**, **Reverb (Freeverb)**, **Delay (simple)**, …  
- **Persistence**: changing algorithm may **ignore** irrelevant stored parameters unless you namespace params (see below).

### 2.4 Parameters (avoid a flat Config explosion)

Options (choose one for the fork and stick to it):

1. **Namespaced Config keys** — e.g. `VarReverbRoom`, `VarDelayFeedback`, each **FourCC** + save/restore; UI shows only fields for the active algorithm. Remote UI lists optional controls by ID. *Simple, explicit.*
2. **Opaque blob + version** — single binary/XML blob per algorithm; harder for Remote UI and hand-editing. *Flexible, less transparent.*
3. **Union of structs** — in memory only; still serialize as separate XML keys for diff friendliness.

Recommendation for a fork: **(1)** with clear prefixes in `Types.h` (`VarReverb…`, `VarDelay…`).

### 2.5 SDRAM and “worst case” memory

- **Statically allocate** the **maximum** delay RAM any **shipped** algorithm needs in a **union** (or separate non-overlapping sections) so **no heap** and no runtime allocation.  
- Document **bytes per algorithm** in this file when you add one.
- If two FX run **in series** later (reverb → delay), reserved RAM = sum of peak usage or a defined **FX chain** policy.

### 2.6 Future: multiple FX (series or parallel)

The **first** milestone is **one** global processor. To leave room for **delay + reverb**:

| Model | Pros | Cons |
|--------|------|------|
| **Single slot** (enum picks reverb *or* delay) | Simplest CPU/RAM | Cannot stack |
| **FX1 + FX2 in series** (send → A → B → return) | Common studio flow | More CPU; order matters |
| **Two sends** (reverb send + delay send on Mixer) | Per-channel balance | Two taps from each bus; more UI |

Document the **intended end state** in your fork README when you pick one; the **send tap** can stay **one stereo bus** until you add a second accumulator (e.g. `sendReverb`, `sendDelay`).

### 2.7 UI pattern

- **Device → “Global FX”** (or **Master FX**) opens a view driven by **current algorithm ID**: sub-handlers draw **ReverbPage**, **DelayPage**, or **Off**.
- Reuse the same **navigation** entry point; avoid **N** separate top-level Device rows unless you want them.

---

## 3. Architecture (audio) — first algorithm (Freeverb)

| Piece | Role |
|--------|------|
| **Reverb DSP core** | `revmodel`, comb, allpass, `tuning.h`, `denormals`; vendor `buffers.h` pattern with delay lines in **SDRAM** (replace logue `__sdram` macro with this fork’s linker section). |
| **Numeric domain** | Freeverb reference uses **float**; STM32H743 has single-precision FPU. Convert **fixed** ↔ **float** at the **GlobalFXEngine** boundary. |
| **Tap / mix point** | **Extend** the master render path in **one pass** so each bus contributes to: (a) the normal dry sum, and (b) the **FX send buffer** scaled by per-channel send. **Avoid** calling `Render()` twice per bus. |
| **Parameter mapping** | Freeverb-specific: map `setroomsize`, `setdamp`, `setwet` / `setdry`, `setwidth` to **Config** variables under `VarReverb…` prefix. |

---

## 4. Data model & persistence

### 4.1 Device / global settings (`Config`)

**Core FX:**

- **VarGlobalFXType** (or similar): Off / Reverb / Delay / …
- **Bypass** (optional if “Off” is enough)
- **Master wet/dry** (applies at engine output unless each algorithm handles it internally — pick one policy)

**Reverb-only (when type = Reverb):**

- Room, damp, width, etc. — **VarReverb…** prefix

**Delay-only (future):**

- Time, feedback, filter — **VarDelay…** prefix

Add **FourCC** values in `Foundation/Types/Types.h` with **ETL_ENUM_TYPE** strings for XML.

### 4.2 Project / per-channel send (`Project`)

- For **one** global FX bus (v1): eight variables **VarChannel1FXSend** … **VarChannel8FXSend** (generic name), or keep **VarChannelNReverbSend** if you only ever plan one send bus — **generic naming** scales better if you add a second send later (`VarChannelNFX2Send`).

Register in `Project`’s variable list; **SaveContent** / **RestoreContent** like channel volumes.

### 4.3 `MixerService`

- Cache **per-channel FX send** alongside channel volume for the audio thread.
- Pass **algorithm ID** + **typed parameters** to **GlobalFXEngine** (or read from Config each buffer).

---

## 5. UI

### 5.1 Global FX page

- **`DeviceView`**: **“Global FX”** → **`ActionShowGlobalFX`**.
- **`GlobalFXView`**: dispatches to algorithm-specific field sets, or one view with conditional fields.

### 5.2 Per-channel send

- **`MixerView`**: second row bound to **VarChannelNFXSend** (or ReverbSend if you keep reverb-specific naming).

---

## 6. Remote UI & compatibility

- Document **VarGlobalFXType** and **algorithm-specific** FourCCs.
- Clients can show **dynamic** panels based on type.

---

## 7. Export / render modes

- **Mixdown**: include global FX when **type ≠ Off** (unless user opts out).
- **Stems**: document whether FX is baked into mix stem only.

---

## 8. Validation checklist

- [ ] CPU headroom on Advance.
- [ ] SDRAM / union sizing for **worst-case** shipped algorithm set.
- [ ] Old projects: default send = 0; default FX type = Off.
- [ ] Switching **VarGlobalFXType** does not corrupt unrelated Config keys.

---

## 9. Implementation order (incremental)

1. **GlobalFXEngine** stub + **master send tap** + **dry-only** output (no DSP). **Project** sends + **Mixer** row.
2. **IMasterFXProcessor** + **FreeverbReverb** implementation + SDRAM buffers.
3. **VarGlobalFXType** + **GlobalFXView** + **VarReverb…** params.
4. Remote UI + render paths.
5. **Second algorithm** (e.g. delay) as a **new class** + **VarDelay…** + UI branch — proves extensibility.

---

## 10. Licensing & attribution

- Per-algorithm **NOTICE** entries (Freeverb lineage, MIT wrappers, etc.).

---

## 11. Fork maintenance

- Rebase from parent; expect conflicts in `AudioMixer`, `MixerService`, `DeviceView`, `Types.h`.
- Feature branch: e.g. `feature/global-fx` (reverb v1).

---

*Last updated: fork planning doc — adjust as your fork evolves.*
