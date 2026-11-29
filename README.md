# h264

H.264/AVC decoder and still-image encoder written in pure Silver, built as a
QuickSilver bundle (`h264.qs`). No native code, no dependencies beyond the
standard library. Version 0.1.0.

> **Early prototype: read this first.** The decoder and encoder interoperate
> with *each other only*. They implement a simplified, project-specific version
> of the H.264 macroblock layer, so they cannot decode streams produced by
> x264, FFmpeg or hardware encoders, and their output does not play in other
> software. [Why it isn't interoperable](#why-it-isnt-interoperable) has the
> details.

## Status

The proof program in `examples/h264test` exercises only part of the code, so
each list below separates what it covers from what is written but has never
been run.

### Decoder

Exercised by the proof program:

- Annex-B and 4-byte length-prefixed NAL streams; SPS, PPS, AUD and
  end-of-stream NAL units.
- Baseline (66) and Main (77) profiles with 4:2:0 chroma.
- I, IDR and P slices with CAVLC, and I slices with CABAC.
- Intra 4×4 macroblocks with residuals, P_L0 16×16 macroblocks, PCM
  macroblocks.
- Malformed input (empty, garbage, truncated, bad profile, bad SEI, missing
  file) yields an error code instead of a crash.

Implemented, not yet exercised:

- Emulation-prevention removal; 1- and 2-byte length prefixes.
- Other profiles up to 244; monochrome, 4:2:2 and 4:4:4 chroma; frame
  cropping (`displayWidth()` / `displayHeight()`).
- Several slices per picture.
- Intra 8×8 and 16×16 macroblocks; P partitions 16×8, 8×16 and 8×8 with their
  8×4, 4×8 and 4×4 sub-partitions; skipped macroblocks; multiple reference
  indices; weighted prediction; motion-vector prediction.
- SEI payload parsing, including HDR detection through `hasHdrSei()`.

### Encoder

- One 8-bit RGB or RGBA image to an Annex-B byte stream: SPS, PPS, AUD, one
  IDR slice, end-of-stream NAL. RGBA input is implemented but unexercised.
- Monochrome, 4:2:0, 4:2:2 or 4:4:4 chroma, with BT.601 limited-range RGB to
  YUV conversion. Only 4:2:0 has been exercised.
- Lossless but **uncompressed**: every macroblock is stored as raw samples, so
  the output is about the size of raw YUV plus a few dozen bytes of headers
  (a 32×16 image encodes to 803 bytes, 768 of them samples).
- Invalid dimensions or settings return an empty `byte[]`.

### Not implemented

- Decoding streams from other encoders (see the next section).
- B, SP and SI slices (error 6).
- The deblocking filter. A stand-in averages the two pixels on each side of
  every 16-pixel macroblock edge, so output is not bit-exact with a conforming
  decoder.
- Picture reordering and reference management: pictures come out in decode
  order from a four-frame FIFO. No POC reordering, sliding window, memory
  management commands or long-term references.
- Field and MBAFF coding (flags are parsed, then ignored), slice groups (FMO),
  redundant slices, data-partitioned slices, bit depths above 8.
- SVC and MVC NAL units (error 6).
- Video encoding: P/B frames, motion search, rate control. `SPEC.md` plans it;
  none of it exists yet.
- Containers: MP4, MKV, WebM and RTP. Input must be a raw H.264 elementary
  stream.

### Why it isn't interoperable

The macroblock layer (`slice_data`) departs from ISO/IEC 14496-10 clause 7.3.5:

- I slices accept only `mb_type` 0–3 (4×4 intra, 16×16 intra, 8×8 intra, PCM).
  The standard defines 0–25 for I slices, with I_PCM = 25.
- P slices accept only `mb_type` 0–7.
- `coded_block_pattern` is read immediately after `mb_type` in every
  macroblock. The standard sends the intra and chroma prediction modes first,
  and never sends a coded block pattern for I_16x16.

NAL framing, SPS, PPS and slice headers follow the standard layout, with one
known slip: the encoder writes `pic_init_qp_minus26` as `ue(v)` instead of
`se(v)`, which differs only when `quantizer` is above 26.

## Requirements

The Silver toolchain (`silverc`). Everything below was verified with
**silverc v0.7.11** on Windows.

## Build

`silverc` resolves output paths relative to the current directory and reports
success without writing anything if the output directory is missing. Create
`build/` first and build from the repository root:

```
mkdir build
silverc h264.srp
```

The result is `build/h264.qs`. `build/` is git-ignored.

A consuming project lists the bundle under `imports` in its `.srp` and then
declares `import * from h264;`. silverc 0.7.11 requires `imports` and
`output` paths to stay inside the manifest's folder, so a project that is not
at the repository root needs a copy of `h264.qs` beside it. A minimal
manifest at the repository root:

```
{
    name: "myapp",
    version: "0.1.0",
    entry: "main.sr",
    sources: ["main.sr"],
    output: "build/myapp.exe",
    imports: ["build/h264.qs"]
}
```

## Usage

Both examples are run from the repository root, with `build/` present and a
manifest like the one above.

### Encode and decode a still image

```silver
import * from h264;

void main() {
    int width = 64;
    int height = 48;
    byte[] rgb = new byte[width * height * 3];
    for (int y = 0; y < height; y++) {
        for (int x = 0; x < width; x++) {
            int at = (y * width + x) * 3;
            rgb[at] = (x * 4) & 255;
            rgb[at + 1] = (y * 5) & 255;
            rgb[at + 2] = 128;
        }
    }
    H264EncoderConfig config = new H264EncoderConfig();
    config.profile(66);
    config.level(30);
    config.chromaMode(1);
    if (h264WriteImage("build/still.h264", config, width, height, rgb) == false) {
        printline("encode failed");
        return;
    }
    H264Image image = h264DecodeImage("build/still.h264");
    if (image.valid() == false) {
        printline("decode failed: " + image.errorMessage());
        return;
    }
    printline(image.width() + "x" + image.height());
    printline("luma(0,0) = " + image.lumaAt(0, 0));
    printline("chroma U(0,0) = " + image.chromaUAt(0, 0));
}
```

### Decode a stream picture by picture

`feed()` may be called repeatedly as chunks arrive; `next()` pops each
picture once it has been decoded.

```silver
import * from h264;

void main() {
    H264Decoder decoder = new H264Decoder();
    decoder.feed(fs.read("build/still.h264"));
    bool more = true;
    while (more) {
        H264Image picture = decoder.next();
        if (picture.valid() == false) {
            more = false;
        } else {
            printline("picture " + picture.width() + "x" + picture.height()
                + " luma(0,0)=" + picture.lumaAt(0, 0));
        }
    }
}
```

Decoded pictures are planar 8-bit YUV (Y, U, V). Converting to RGB is left to
the caller.

## API

### Functions

| Function | Description |
|---|---|
| `H264Image h264DecodeImage(string path)` | Decode the first picture of a raw H.264 file. |
| `H264Image h264DecodeImageBytes(byte[] data)` | Same, from a buffer. |
| `H264Image h264DecodeImageBytesPacked(int[] data)` | Same, from an `int[]` holding one 0–255 value per byte. |
| `byte[] h264EncodeImage(H264EncoderConfig config, int width, int height, byte[] rgb)` | Encode one still image to Annex-B bytes. Empty on invalid input. |
| `bool h264WriteImage(string path, H264EncoderConfig config, int width, int height, byte[] rgb)` | Encode and write to `path`. `false` if encoding fails or the write throws. |

`h264EncodeImage` requires `width` and `height` to be positive multiples of
16, at most 16384 each and at most 268,435,456 pixels together, and
`rgb.length` to be exactly `width * height * 3` (RGB) or `width * height * 4`
(RGBA; alpha is ignored).

### `H264Image`

A decoded picture, or an invalid placeholder after a failure.

| Method | Returns |
|---|---|
| `valid()`, `error()`, `errorMessage()` | Success flag, error code (see below), short description. |
| `width()`, `height()` | Coded size, a multiple of 16. |
| `displayWidth()`, `displayHeight()` | Size after SPS cropping. |
| `lumaAt(x, y)`, `chromaUAt(x, y)`, `chromaVAt(x, y)` | One 8-bit sample. `0` outside the picture. |
| `planeAt(plane, x, y)` | Same through one index: 0 = Y, 1 = U, 2 = V. |
| `lumaPlane()`, `chromaUPlane()`, `chromaVPlane()` | The packed `int[]` plane, row-major. |
| `isMonochrome()`, `isChroma420()`, `isChroma422()`, `isChroma444()`, `chromaFormatIdc()` | Chroma format. |
| `profileIdc()`, `levelIdc()` | From the SPS. |
| `bitDepthLuma()`, `bitDepthChroma()` | From the SPS; 8 in every supported stream. |
| `hasHdrSei()` | An HDR SEI was seen. |
| `frameMbsOnly()` | `frame_mbs_only_flag` from the SPS. |
| `fieldPic()` | Always `false`: field coding is not decoded. |

### `H264Decoder`

Stateful decoder for streaming input.

| Method | Description |
|---|---|
| `feed(byte[] data)`, `feed(int[] data)` | Append bytes to the input stream. |
| `H264Image next()` | Pop the next decoded picture in decode order. Returns an invalid image with error 8 when none is ready, or with the stream's error if one occurred. |
| `int pictureCount()` | Pictures decoded so far. |
| `int profileIdc()`, `int levelIdc()` | From the active SPS; `0` until one has been seen. |
| `bool valid()`, `int error()`, `string errorMessage()` | Stream-level error state. |
| `reset()` | Discard buffered bytes, parameter sets, reference frames and queued pictures. |

### `H264EncoderConfig`

Every setter returns the config, so calls can be chained.

| Option | Default | Effect |
|---|---|---|
| `profile(int)` | 66 | `profile_idc`. Accepted: 66 (Baseline), 77 (Main), 100, 110, 122, 244. |
| `level(int)` | 30 | `level_idc`; 30 means level 3.0. Range 10–62. |
| `chromaMode(int)` | 1 | 0 = monochrome, 1 = 4:2:0, 2 = 4:2:2, 3 = 4:4:4. Baseline requires 4:2:0. |
| `useCabac(bool)` | `false` | Write the slice with CABAC. Not allowed with Baseline. **Placeholder**, see below. |
| `quantizer(int)` | 24 | Accepted range −1 to 51. No effect: the output is uncompressed. |
| `bitDepth(int)` | 8 | Must be 8. |
| `speed(int)` | 5 | Accepted range 0–10. No effect. |
| `useBFrames(bool)` | `false` | Must be `false`. |
| `use8x8(bool)` | `false` | Requires profile 100 or higher. No effect. |
| `stillPicture(bool)` | `true` | No effect. |
| `targetBitrateKbps(int)` | 0 | No effect. |

The CABAC path is a placeholder: it produces a well-formed slice that codes
no samples or coefficients, so the picture decodes to flat neutral grey. It
exists to exercise the CABAC decoder. Leave `useCabac` off for real pixels.

### Error codes

| Code | Meaning | Typical cause |
|---|---|---|
| 0 | OK | |
| 1 | Not H.264 | No start code found, or `forbidden_zero_bit` is set. |
| 2 | Empty input | Zero-length buffer or file. |
| 3 | Malformed NAL unit | Truncated SPS or SEI, Exp-Golomb overrun. |
| 4 | Missing or invalid header | Slice before SPS/PPS, PPS pointing at another SPS, cropping that leaves no picture. |
| 5 | Slice decode failure | Truncated slice data, unsupported macroblock type. |
| 6 | Unsupported tool | `profile_idc` above 244, B/SP/SI slice, SVC/MVC NAL unit. |
| 7 | Limit exceeded | Frame over 16384 pixels on an axis or over 268,435,456 pixels in total. |
| 8 | No picture available | `next()` called before a picture was decoded. |
| 9 | Reserved for encoder settings | Not returned: the encoder yields an empty array instead. |
| 10 | File unreadable | Empty path, missing file, read error. |

## Tests

`examples/h264test/demo.sr` is the proof program. It has no test framework:
it encodes and decodes a 32×16 image, exercises packed and length-prefixed
input, file output, the streaming decoder, a hand-built CAVLC fixture, a CABAC
round trip, a P-slice inter frame and a set of corrupt inputs, printing one
`h264test:` line per check. It ends with `h264test: ALL GREEN` and exit code
0, or with `h264test: FAIL ...` and exit code 1.

Build it into `build/` and run it from the repository root, because it reads
and writes `build/roundtrip.h264`:

```
silverc h264test.srp
.\build\h264test.exe
```

`h264test.srp` at the repository root is the manifest to use. The original
`examples/h264test/demo.srp` reaches up to `../../build/` for its import and
output, which silverc 0.7.11 rejects.

On toolchains where `fs.write` did nothing, the file round trip is reported
as `disk roundtrip skipped` instead of `disk roundtrip MATCH`.

## Project layout

```
h264.srp              Manifest for the bundle; output is build/h264.qs
h264test.srp          Manifest for the proof program; output is build/h264test.exe
src/
  h264.sr             Module entry (mod export h264)
  bits.sr             Bit reader and writer, NAL scanning, prediction helpers
  params.sr           SPS, PPS and slice-header parsing
  decode.sr           H264Image, H264Decoder, CAVLC and CABAC decoding
  encode.sr           H264EncoderConfig, CABAC encoder, h264EncodeImage, h264WriteImage
examples/h264test/    Proof program (demo.sr and its original manifest)
SPEC.md               Design contract and roadmap
```

## Spec

`SPEC.md` is the contract the code is being built towards. It targets the full
H.264 toolset (inter encoding, rate control, SEI/HDR, picture management)
across four milestones. The code is at an early stage of that plan: `SPEC.md`
describes the destination, this README describes what exists today.

## License

None declared. `h264.srp` carries `Copyright 2026 Silver`.
