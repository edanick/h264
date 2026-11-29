# H.264 / AVC codec (`h264.qs`)

> **TL;DR for AIs:** Pure-Silver H.264 decoder + encoder shipped as one
> QuickSilver bundle `h264/build/h264.qs`. This file is the contract;
> normative MUST / MUST NOT / SHOULD / MAY keywords apply. The original
> charter stands: cover ALL functionality H.264 has to offer — the
> checklist in S3 enumerates it, references in S1.5/S1.6 are the ground
> truth. `h264.qs` owns only the H.264 bitstream (NAL units, decoded
> planar YUV); containers (MP4 `avcC`, Annex-B file framing, RTP) belong
> to the consumer/muxer — `h264.qs` MUST NOT know MP4 boxes exist,
> muxers MUST NOT know CAVLC/CABAC exist.

## S0. How to read this spec (prerequisites)

Read before writing any code:

1. `REQUIRED_CODE_STYLE.md` — `i++` loops; whole-string `==`/`startsWith`/
   `endsWith`, never per-char chains. No comments unless asked.
2. `SILVER_REASON_OF_EXISTENCE.md` — terse `private` guts + full-word
   `public` wrappers (`width`/`height`, never `w`/`h`; `x`/`y` exempt).
3. `av1/SPEC.md` — sibling video-codec contract; follow its S0–S7 shape,
   error-code discipline, and milestone style.
4. `png-codec/SPEC.md` — sibling pattern for API shape, packed `int[]`
   memory discipline, and test plan.
5. `DOCS/222. qs lib files.md` — producing/consuming `.qs` bundles.
6. `DOCS/254. native modules.md` — the only native bridge. `h264.qs` adds NONE.

## S1. What H.264 is, and where the boundary sits

### S1.1 Definition

H.264/AVC (ITU-T H.264 / ISO/IEC 14496-10) is a block-based video codec:
macroblock (MB) partitioning, intra/inter prediction, integer transform +
quantization, CAVLC/CABAC entropy coding, in-loop deblocking, and a
NAL-unit bitstream. It targets broadcast, streaming, storage, and
real-time communication. The normative source is the H.264
specification (currently H.264 (11/2024) / ISO 14496-10:2024); when in
doubt, the spec text wins over any reference implementation.

### S1.2 Layering rule (hard boundary)

| Concern | Owner |
|---|---|
| NAL/Annex-B framing, emulation-prevention, Exp-Golomb, SPS/PPS, slice/slice-header, CAVLC/CABAC, prediction, transform/quant/inverse, deblocking, DPB/reference management, SEI parse (subset in S2.9) | `h264.qs` |
| MP4 boxes/`avcC`, Matroska/WebM, IVF-style framing, RTP packetization, `avc1` sample assembly | consumer/muxer |
| YUV<->RGB, chroma upsample, alpha merge, RGBA output, display/HDR tone-mapping | consumer — codec outputs planar YUV |

Handoff:

- `h264.qs` inputs: `byte[]`/`int[]` Annex-B byte stream or raw NAL
  sequence, + SPS/PPS out-of-band (e.g. from `avcC`).
- `h264.qs` outputs: decoded planar YUV per presented picture, in
  presentation (DPB output) order, plus SPS/PPS/SEI fields for
  cross-checking.

### S1.3 Deliverable

`h264/h264.srp` (`type: quicksilver`), sources `src/*.sr`, output
`build/h264.qs`, `imports: []` (fs IO is a compiler builtin, DOCS 50-52).
Consumers declare the bundle under `imports`, then `import * from h264;`.

```silver
import * from h264;

void main() {
    H264Image image = h264DecodeImage("hero.mp4");
    if (image.valid() == false) {
        printline(image.errorMessage());
        return;
    }
    printline(image.width() + "x" + image.height());  // e.g. 1920x1080
    printline(image.lumaAt(0, 0));
}
```

### S1.4 Hard constraints (no exceptions)

- Pure Silver (`.sr`); MUST NOT add `.c/.h/.ps1/.bat/.sh`, shells, or linkers.
- No new native grants, no `#on` regions (fs IO is a compiler builtin).
  `h264.qs` adds NONE.
- MUST run identically under `silveri` and `silverc`.
- Corrupt/truncated/hostile input MUST produce error codes, never a crash.
- Memory-lean from day one: planes live in packed `int[]` scratch, not
  `byte[]` (a `byte[]` costs 8 bytes/element in Silver); reuse scratch,
  lazy materialisation; check caps (S6.2) BEFORE any allocation.

### S1.5 Reference repos (clean-room study)

- `itu-t H.264` / `ISO/IEC 14496-10` — THE normative spec. All syntax/
  semantics below trace to Clauses 6–8 and Annexes A–G. When in doubt,
  the spec text wins.
- `FFmpeg` (`libavcodec/h264*`) — reference decoder behaviour, error-code
  shaping, SPS/PPS/slice parsing, CAVLC/CABAC tables.
- `videolan/x264` — reference encoder; model for encoder API (presets,
  constant-QP vs target-bitrate, quality/speed trade-offs).
- `xiph/rav1e` / `libaom` — encoder preset/rate-control naming inspiration
  only (not H.264 correctness sources).
- `google/angle` / `WebRTC` (`libwebrtc` H.264 wrappers) — RTP/Annex-B
  handling inspiration for the consumer side (out of scope for `h264.qs`).

### S1.6 Normative references (where each feature lives)

| Feature | Spec location |
|---|---|
| NAL units, RBSP, emulation prevention, Annex-B, Exp-Golomb | Clause 7, Annex B |
| SPS/PPS, SEI, slice, slice header, picture/frame/field structure | Clause 7 |
| Profiles, levels, constraints | Annex A |
| CAVLC/CABAC syntax, coefficient coding | Clause 9.3, Annex 9.3/9.5 |
| Intra/inter prediction, transform/quantization | Clauses 8.3–8.5 |
| Deblocking filter | Clause 8.7 |
| DPB, reference picture management, HRD/decoder model | Clauses 8.2, 6.2–6.5, Annex C |
| SVC/MVC profiles (informative unless profile selected) | Annex G/H |

## S2. Format summary (what the code implements)

### S2.1 NAL framing and RBSP

Bitstream = ordered NAL units. Two packings:

- **Annex-B** (default file input): `0x000001` / `0x00000001` start-code
  prefixes separate NAL units.
- **Length-delimited** (MP4/RTP-derived): 4-byte (or 2/1-byte) big-endian
  length prefix per NAL unit; decoder MUST accept both (S4).

NAL header (1 byte): `forbidden_zero_bit(1)=0 | nal_ref_idc(2) |
nal_unit_type(5)`.

| Type | Name | Layer-specific |
|---|---|---|
| 1 | Coded slice of a non-IDR picture | slice data |
| 2 | Coded slice partition A | data partitioning |
| 3 | Coded slice partition B | data partitioning |
| 4 | Coded slice partition C | data partitioning |
| 5 | Coded slice of an IDR picture | slice data |
| 6 | SEI | supplemental |
| 7 | SPS | parameter set |
| 8 | PPS | parameter set |
| 9 | Access unit delimiter | alignment |
| 10 | End of sequence | EOS |
| 11 | End of stream | EOS |
| 12 | Filler data | padding |
| 13–18 | Reserved (SVC/MVC extensions / skip) | — |
| 19 | Coded slice extension | SVC |
| 20 | Coded slice layer extension (MVC) | MVC |
| 21–31 | Reserved | — |

RBSP: byte-unstuffing MUST remove `0x03` after `0x00 0x00` (emulation
prevention, Annex B). Trailing `rbsp_trailing_bits` (`stop_one_bit` +
zero alignment) MUST be validated. `nal_unit_type` unknown/reserved
MUST be skipped by size, never fatal, unless structurally required.

### S2.2 Exp-Golomb and bit parsing

- `ue(v)` unsigned, `se(v)` signed, `te(v)` truncated unary, `u(n)`,
  `k-th order Exp-Golomb` (`ue`/`se` for `k>0`, Clause 9.1) MUST all be
  implemented by one bit-reader (MSB-first).
- Bit-reader MUST fail cleanly past end-of-RBSP (error 3/5, S6.1) —
  never read past buffer, never loop unboundedly on hostile `exp_golomb`.

### S2.3 SPS (`seq_parameter_set_rbsp()`)

Fields (Clause 7.3.2.1): `profile_idc`, `constraint_set*_flag`,
`level_idc`, `seq_parameter_set_id`, `chroma_format_idc` (0 mono,
1 4:2:0, 2 4:2:2, 3 4:4:4), `bit_depth_luma_minus8`,
`bit_depth_chroma_minus8`, `seq_scaling_matrix_present_flag` +
scaling lists (4x4/8x8, `Scale4x4`/`Scale8x8`), `log2_max_frame_num_minus4`,
`pic_order_cnt_type` (0/1/2), `max_num_ref_frames`, `gaps_in_frame_num_value_allowed_flag`,
`pic_width_in_mbs_minus1`, `pic_height_in_map_units_minus1`,
`frame_mbs_only_flag`, `mb_adaptive_frame_field_flag`,
`direct_8x8_inference_flag`, `frame_cropping_flag` + crop offsets,
`vui_parameters_present_flag` (+ VUI: aspect ratio, overscan, video
signal type, chroma loc, timing/HRD, low-delay, pic struct, bitstream
restriction), `frame_id` high-profile extensions.

### S2.4 PPS (`pic_parameter_set_rbsp()`)

Fields (Clause 7.3.2.2): `pic_parameter_set_id`, `seq_parameter_set_id`,
`entropy_coding_mode_flag` (0 CAVLC, 1 CABAC), `pic_order_cnt_type`
inheritance, `num_slice_groups_minus1` + slice-group maps (0–6),
`num_ref_idx_l0_default_active_minus1`, `num_ref_idx_l1_default_active_minus1`,
`weighted_pred_flag`, `weighted_bipred_idc`, `pic_init_qp_minus26`,
`pic_init_qs_minus26`, `chroma_qp_index_offset`, `deblocking_filter_control_present_flag`,
`constrained_intra_pred_flag`, `redundant_pic_cnt_present_flag`,
`transform_8x8_mode_flag`, `pic_scaling_matrix_present_flag`,
`second_chroma_qp_index_offset`, plus High-profile extension
(`transform_8x8`, 8x8 scaling matrices, `bezier`? no — see spec).

### S2.5 Slice and slice header

Types: `0 P`, `1 B`, `2 I`, `3 SP`, `4 SI`, `5 IDR`, `6–9` (`P/B/I/SP`
with `all_slices_in_pic` variants in newer spec). Slice header
(Clause 7.3.3): `first_mb_in_slice`, `slice_type`, `pic_parameter_set_id`,
`frame_num`, `field_pic_flag`, `bottom_field_flag` (frame/field/MBAFF),
`idr_pic_id`, `pic_order_cnt_lsb` / `delta_pic_order_cnt_*`,
`redundant_pic_cnt`, `direct_spatial_mv_pred_flag`, `num_ref_idx_*_active_minus1`,
`ref_pic_list_modification()`, `pred_weight_table()`, `dec_ref_pic_marking()`
+ `memory_management_control_operation`, `cabac_init_idc`, `slice_qp_delta`,
`sp_for_switch_flag`, `slice_alpha_c0_offset_div2`,
`slice_beta_offset_div2`, `slice_group_change_cycle`, plus
`explicit_weighting`, `disable_deblocking_filter_flag`.

### S2.6 Profiles and levels (Annex A) — limits

| Profile | Name | Bit depth | Chroma |
|---|---|---|---|
| 66 | Baseline | 8 | 4:2:0, no CABAC, no B-slices |
| 77 | Main | 8 | 4:2:0, CABAC + B-slices |
| 88 | Extended | 8 | 4:2:0/4:2:2, data partitioning, SI/SP, CAVLC-only |
| 100 | High | 8/9/10 | 4:2:0/4:2:2/4:4:4, 8x8 transform |
| 110 | High 10 | 10 | 4:2:0/4:2:2/4:4:4 |
| 122 | High 4:2:2 | 8–10 | 4:2:2/4:4:4 |
| 244 | High 4:4:4 Predictive | 8–14 | 4:4:4, lossless (`qp=0`) |
| 44 | CavLC 4:4:4 Intra | 8–14 | 4:4:4 intra-only |
| 83/86 | SVC/MVC | 8–10 | 4:2:0 (scalable/multiview) |

Levels 1–6.2 constrain max frame size/fps, macroblock rate, bitrate,
CPB/DPB size (HRD), and max reference frames. Decoder MUST fail cleanly
above level caps (S6.2); encoder MUST NOT write a level higher than the
minimum required.

### S2.7 Entropy coding: CAVLC and CABAC

- **CAVLC** (Clause 9.3.2): `coeff_token`, `trailing_ones_sign_flag`,
  `level_prefix/suffix`, `total_zeros`, `run_before`, tables
  `Coeff_token` (4x4/8x8), `Level`, `Zero_base`, `Total_zeros`, `Run_before`;
  `nC` update from `nC` table.
- **CABAC** (Clause 9.3.3): context modelling (Table 9-5 per syntax
  element: `mb_type`, `sub_mb_type`, `transform_size_8x8_flag`,
  `coded_block_flag`, `mb_skip_flag`, `mb_field_encoding`,
  `delta_mvd`, `mvd_0/1`, `ref_idx`, `coeff_abs_level_remaining`,
  `coeff_abs_level_m1`, `coeff_sign`, `mb_qp_delta`, `mb_class`,
  `mb_pcm_flag`, `skip_run`, `coeff_token` (CAVLC compat), etc.),
  `CABAC initialization` (`Init_nC`/`Init_tab`), arithmetic decoding
  (`aL`/`aQ`/`prob` updates), bypass bins, `bypassMax (?=14)`,
  `QpPrimeY` quantizer, `Coeff_abs_level_remaining` bins.
- Decoder MUST implement both; encoder MUST support both (S3).

### S2.8 Block structure, prediction, transform, quantization

- MB types: `I_4x4`/`I_8x8`/`I_16x16`, `SKIP`, `P_16x16`/`P_16x8`/
  `P_8x16`/`P_8x8` (with sub-MB `P_8x8/P_8x4/P_4x8/P_4x4`), `B_*`
  (16x16/16x8/8x16/8x8 + sub-MB), `SI/SP`.
- Intra luma: `I_NxN` (4x4, direction 0–8: vertical/horizontal/DC/diagonals),
  `I_16x16` (0–7 modes), `I_8x8` (High). Chroma: `DC_H`, `DC_V`, `DC_P`,
  `H`, `V`, `P` (plane).
- Inter: MVs `mvdx/mvdy` (`mvd`), `ref_idx`, spatial/temporal direct
  mode (`B_Direct_*`), weighted prediction (`pred_weight_table`),
  multiple reference frames, MBAFF/field coding, 8x8 partition MVs.
- Transform: 4x4 integer DCT (`Transform4x4`), 8x8 (`Transform8x8`,
  High), Hadamard 2x2/4x4 DC, `QpPrimeY` quantizer (Clause 8.5.3),
  quantization matrices (`Scale4x4`/`Scale8x8`, `QpPrimeY` /
  `QpPrimeC`), lossless (`qp=0`, High 4:4:4).
- Deblocking (Clause 8.7): `aL`/`aQ` tables (`Alpha`/`Beta`/`tC0`),
  `filter_offset_a/b`, boundary strength (`bs`), normal filter, simple
  filter (chroma DC).

### S2.9 SEI, HRD, DPB, and supplemental data

- SEI types (Clause 7.3.6): user data unregistered/registered, pic
  timing, filler payload, mastering display colour volume (HDR10),
  content light level, recovery point, buffer period, frame packing,
  decoded reference picture marking, scenecut info, picture snapshot,
  progressive reordering, sub_seq info, etc. Decoder MUST parse and
  surface HDR SEI (S2.10); unknown SEI payloads MUST be skipped by size.
- HRD/CPB/DPB (Clauses 6.2, 8.2, Annex C): `nal_hrd_parameters` /
  `vcl_hrd_parameters` (CPB size/delay, bit rate, offsets), `pic_struct`,
  `poc`, DPB output ordering, `ref_pic_list_reordering`, `marking`,
  low-delay output.
- VUI/SPS `timing_info` (fps/pal), `video_full_range_flag` /
  `colour_primaries`/`transfer_characteristics`/`matrix_coefficients`
  (when `video_signal_type_present_flag`), `chroma_loc_info`.

### S2.10 Containers and colour/HDR signaling

- `h264.qs` emits Annex-B byte stream (with start codes) and/or RAW NAL
  sequence; MP4 `avcC` (SPS/PPS out-of-band) and length-delimited
  packing are consumer-side helpers.
- Colour: `matrix_coefficients` (0 identity/GBR, 1 BT.709, 5/6/7 BT.601,
  9 BT.2020), `video_full_range_flag`, `chroma_format_idc`, `bit_depth_*`,
  `seq_scaling_matrix`. Codec outputs planar YUV (+ optional GBR
  passthrough for High 4:4:4); RGB conversion is consumer-side.
- HDR: SEI mastering-display + content-light surfaced as metadata only
  (no PQ/HLG display mapping in v1).

## S3. Functionality checklist ("all functionality H.264 has to offer")

v1 = first deliverable, v2 = follow-up. A feature is done when its decode
path + (where encoder applies) encode path is covered and proved by
vectors (S7.1).

### Decoder

| # | Feature | Where | Ver |
|---|---|---|---|
| 1 | NAL parse: all listed NAL types, Annex-B + length-delimited framing, emulation-prevention removal, trailing bits check | framing | v1 |
| 2 | Exp-Golomb (ue/se/te/u/k-th) + bit reader with clean truncation | bits | v1 |
| 3 | SPS: all profiles/levels, chroma formats 0–3, bit depths 8–14, scaling matrices, frame/field/MBAFF, cropping, VUI/HRD | sps | v1 |
| 4 | PPS: CAVLC/CABAC select, slice groups (0–6), weighted pred, chroma QP offsets, deblocking control, 8x8 transform | pps | v1 |
| 5 | Slice header: all slice types (P/B/I/SP/SI/IDR), ref-pic list mod, weighted pred, dec-ref-marking + MMCO, cabac_init_idc, deblocking offsets | slice | v1 |
| 6 | CAVLC coefficient decode (4x4/8x8, `nC` update, full tables) | cavlc | v1 |
| 7 | CABAC arithmetic decode: context tables, init, updates, bypass, `Coeff_abs_level_remaining` | cabac | v1 |
| 8 | Intra prediction: 4x4 (9 modes), 8x8 (9 modes), 16x16 (8 modes), chroma DC/H/V/P | pred | v1 |
| 9 | Inter prediction: 16x16/16x8/8x16/8x8 + sub-MB, MV/MVD, ref_idx, direct mode, weighted pred, multi-ref, MBAFF | pred | v1 |
| 10 | Transform/quant: 4x4 + 8x8 integer DCT, Hadamard DC, `Scale4x4`/`Scale8x8` matrices, `QpPrimeY`, lossless | transform | v1 |
| 11 | Deblocking: normal + simple, per-MB boundary strength, `alpha`/`beta`/`tC0` tables | filter | v1 |
| 12 | Reference/DPB management: POC (types 0–2), ref marking, MMCO, output ordering, low-delay | dpb | v1 |
| 13 | SEI parse: user data, pic timing, filler, HDR mastering/content-light, recovery point, frame packing | sei | v1 |
| 14 | Profiles/levels enforcement: Baseline/Main/Extended/High/High10/High422/High444/CavLC444; level caps cleaned | prof | v1 |
| 15 | Error resilience: `constrained_intra_pred`, redundant slice (`redundant_pic_cnt`), slice groups, dec-ref-marking, independent slices | resil | v1 |
| 16 | Film-grain? (n/a — n/a in H.264) | — | — |
| 17 | SVC/MVC decode (Annex G/H, `nal_unit_type` 19/20) | scale | v2 |

### Encoder

| # | Feature | Where | Ver |
|---|---|---|---|
| 18 | Headers: emit SPS/PPS/SEI/AUD/EOS, slice headers (P/B/I/SP/SI/IDR decision), deblocking offsets | enc hdr | v1 |
| 19 | Still/intra-only encode (Baseline/High 4:4:4 Intra) | enc still | v1 |
| 20 | Full inter encode: P/B slices, MV search (16x16 → 4x4 partitions), weighted pred, multi-ref, direct mode, CABAC/CAVLC select | enc pred | v2 |
| 21 | Rate control: constant QP vs target-bitrate (CBR/VBR), GOP control, `qp` per-MB, two-pass stats | enc rc | v2 |
| 22 | Speed/quality presets (0–10, ultrafast→veryslow), tuning (psnr/ssim, zerolatency/fastdecode) | enc speed | v2 |
| 23 | Profiles/levels/tier select: profile + level + chroma + bit-depth lock, 8x8 + CABAC + B-slices knobs | enc prof | v1 |
| 24 | Headers honesty: never write illegal combo (e.g. Baseline+CABAC, level above cap) | enc prof | v1 |
| 25 | End-to-end vectors: decode streams from x264/FFmpeg → playable; encode path validated by FFmpeg/x264 decode roundtrip | enc proof | v2 |

### Out of scope

- Container muxing beyond emitted Annex-B/RAW NAL output; MP4/WebM/Matroska/RTP muxers are consumer-side.
- YUV->RGB conversion, chroma upsample, HDR display mapping — consumer-side.
- SVC/MVC temporal/spatial scalability decode is v2 (header parse in v1).

## S4. Module API (`mod export h264`)

Mirrors `png.qs` + `av1.qs` shape (consumer story first). Public wrappers
thin over terse private guts:

```silver
import * from h264;

void main() {
    H264Image image = h264DecodeImage("hero.mp4");
    if (image.valid() == false) {
        printline(image.errorMessage());
        return;
    }
    printline(image.width() + "x" + image.height());
    printline(image.lumaAt(0, 0));
    // streaming video: use H264Decoder + feed(...) / next(...) loops
}
```

- `class H264Image` (still image or one presented picture):
  - `width()`, `height()`, `displayWidth()`, `displayHeight()` (crop-aware),
    `valid()`, `error()` (int, S6.1), `errorMessage()`.
  - `bitDepthLuma()`, `bitDepthChroma()`, `isMonochrome()`, `isChroma420()`,
    `isChroma422()`, `isChroma444()`, `profileIdc()`, `levelIdc()`,
    `chromaFormatIdc()`, `fieldPic()` (bool), `frameMbsOnly()`,
    `hasHdrSei()` (bool).
  - `lumaAt(x, y)`, `chromaUAt(x, y)`, `chromaVAt(x, y)` (ints, 0 outside);
    `lumaPlane()` / `chromaUPlane()` / `chromaVPlane()` -> `int[]` (packed, lazy);
    `planeAt(int planeIndex, int x, int y)`.
- `class H264Decoder` (stateful, incremental):
  - `bool valid()`, `int error()`, `string errorMessage()`.
  - `void feed(byte[] data)` / `void feed(int[] data)` (append NALs);
    `int pictureCount()` (decoded & queued), `H264Image next()` (next
    presented picture or invalid when need more data / EOS),
    `void reset()`, `int profileIdc()`, `int levelIdc()`.
- `H264Image h264DecodeImage(string path)` — first presented picture
  (IDR / first frame), unreadable file = invalid (code 10).
- `H264Image h264DecodeImageBytes(byte[] data)` — same, memory buffer.
- `H264Image h264DecodeImageBytesPacked(int[] data)` — packed path, no copy.
- `byte[] h264EncodeImage(H264EncoderConfig config, int width, int height, byte[] rgb)` —
  still/intra-only bytes out (Annex-B). Empty on bad shape.
- `bool h264WriteImage(string path, H264EncoderConfig config, int width, int height, byte[] rgb)` —
  encode + write, per DOCS 52.
- `class H264EncoderConfig`:
  - `profile(int p)` / `level(int l)` / `speed(int s)` (0-10) /
    `quantizer(int q)` (0-51, -1 for bitrate) / `targetBitrateKbps(int b)` /
    `chromaMode(int m)` (0 mono, 1 420, 2 422, 3 444) / `bitDepth(int d)` /
    `useCabac(bool b)` / `useBFrames(bool b)` / `use8x8(bool b)` /
    `stillPicture(bool b)` — fluent chain.
- Internal helpers: `h264`-prefixed free functions (`h264ReadExpGolomb`,
  `h264ParseSps`, `h264ParsePps`, `h264DecodeSliceHeader`,
  `h264DecodeCavlc`, `h264DecodeCabac`, `h264IntraPredict4x4`,
  `h264InterPredict`, `h264Deblock`, `h264NalIsLayerSpecific`, ...)
  — flat-bundle-unique, never public API.

## S5. Dependencies

- None beyond std (`fs` file IO, compiler builtin; DOCS 50-52).
- `png-codec/SPEC.md` S4.1 lesson inherited: packed `int[]` plane buffers,
  reused scratch, lazy materialisation.

## S6. Errors, limits, and hostile-input rules

### S6.1 Error codes (0 = ok, never throw)

| code | meaning |
| --- | --- |
| 0 | ok |
| 1 | not H.264 (bad start code, reserved NAL where structural, bad `forbidden_zero_bit`) |
| 2 | empty input (mid-NAL truncation lands at 3: walk fails first) |
| 3 | malformed NAL tree (bad sizes, Exp-Golomb overrun, truncated header/payload, emulation-prevention corruption, trailing garbage) |
| 4 | missing/invalid mandatory header (SPS/PPS absent, broken VUI/HRD, bad profile/level) |
| 5 | slice / coefficient decode failure (CAVLC/CABAC underflow, bad MB/slice dims/size, packet overrun) |
| 6 | unsupported tool/level (profile > 244, chroma > 444, level above cap, SVC/MVC in v1 build) |
| 7 | decode limits exceeded (dims > cap, pixel count > cap, MB count > cap, buffer overrun guard) |
| 8 | no decodable presented picture |
| 9 | encoder config invalid (profile/chroma/bit-depth combo illegal, speed/quantizer out of range) |
| 10 | file unreadable |

### S6.2 Decode caps

- Frame dims: `width <= 16384`, `height <= 16384` (coder hard cap;
  level dictates lower caps — cap MUST be enforced before allocation);
- Total pixels per frame <= 268M; allocated planes follow level caps,
  checked *before* any allocation;
- NAL size: length prefix MUST be validated against remaining bytes;
  NAL chain total grows only as fed, no speculative allocation;
- MB/slice counts: checked against SPS dims and `frame_num` before
  decoding any MB (no arithmetic overflow);
- Unknown/reserved NAL types are skipped (payload sized), never fatal,
  unless structurally required.

### S6.3 Encoder honesty

Only write headers whose constraints actually hold (Annex A): never
write Baseline with CABAC/B-slices/8x8, never profile High with mono
mismatch, never a level higher than minimum required, never
`frame_mbs_only_flag` inconsistent with MBAFF content.

## S7. Test plan and phasing

### S7.1 Test vectors (`examples/h264test/demo.sr`, `#on`-free)

Vectors generated once by reference encoders outside the repo
(FFmpeg/libavcodec, x264 acceptance streams):

1. NAL framing: Annex-B stream, length-delimited stream, `avcC`
   out-of-band SPS/PPS — parse dims, walk counts, print NAL count per
   type (must match oracle).
2. Still picture: Baseline/Main/High 8-bit, mono/420/422/444, each
   `chroma_format_idc`, High 4:4:4 lossless (`qp=0`). Print dims +
   sampled luma/chroma.
3. Decode sample vectors: P/B/I/SP/SI/IDR slices, CAVLC and CABAC,
   4x4/8x8/16x16 intra, 16x16→4x4 inter, weighted pred, multi-ref,
   deblocking strengths. Each tool toggled individually.
4. Slice groups / redundancy: slice-group maps 0–6, redundant slices,
   MMCO / mark-all-unavailable, MBAFF field pics.
5. SEI: user data, pic timing, HDR mastering/content-light, recovery
   point; verify pass-through values match oracle SEI parser.
6. In-memory roundtrip: `h264EncodeImage` -> decode -> byte-compare
   Y plane (MATCH/MISMATCH); dims and sampled pixels must match exactly
   (lossless `qp=0` only).
7. Corrupt inputs (bad start code, truncated mid-NAL, Exp-Golomb overrun,
   flipped CABAC bit, emulation-prevention corruption): each must be
   invalid, never crash. Surprise = failure, exit 1; all green = exit 0.

### S7.2 Milestones

- M1: NAL walker + SPS/PPS parse + error skeleton + intra-only decode
  skeleton. Vectors partial (items 1–2). Proof: `examples/h264test`
  skeleton green (dims print).
- M2: CAVLC + CABAC + slice/MB structure + intra prediction +
  transform/quant (S3 items 4–8) -> still-picture decode end-to-end.
  Proof vectors 2–3 partial.
- M3: Inter prediction + deblocking + DPB/ref management (S3 items
  9–12) -> videos decode from oracle streams.
- M4: SEI/HDR + encoder still/intra (S3 items 13–14, 18–19, 23–24) +
  full encoder inter (S3 items 20–23, 25). Proof: vectors 4–6 green.

### S7.3 Known gaps (documented, like png S5)

v1 keeps HDR/SEI as metadata only (no PQ/HLG display mapping); no
MP4/WebM/Matroska/RTP muxing (Annex-B/RAW NAL helpers only); SVC/MVC
decode is v2 (header parse in v1); encoder v1 is intra-only/still-only;
full motion encoder follows in v2 milestones.

Toolchain gaps found during AV1 M1 (silverc/silveri 0.7.9.4 — verify
when the toolchain updates; retest applies to `h264.qs`):

- **Never name a local `ref`** in any `.qs`-bundled source.
- **Compiler output paths are CWD-relative, not .srp-relative.** Run
  `silverc h264.srp` from `h264/` so `build/` lands in the right place.
- **silverc reports "compilation successful" without writing anything
  when the output directory does not exist.** Always create `build/`
  first; verify the artifact exists after every bundle build.
- **silveri cannot resolve `import * from h264` for a bare `.sr`** (no
  bundle-import mechanism for interpreted files) — all proof runs use
  compiled exes.
