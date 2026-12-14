# qwen4-russian-fix-polystrata

Prebuilt `strata-poly.exe` (PolyStrata engine, version 0.1.66) compiled for both NVIDIA Ada (`sm_89`) and Blackwell (`sm_120` / `sm_120a`) so it can run **Qwen4-35B-A3B UD-Q4_K_XL Russian-Fix BF16ngram** (and other `strata-poly` models) on Windows x64.

This repository only carries the compiled engine build and its build information. The engine source and this build are MIT-licensed — see [LICENSE](LICENSE).

## Links

- Model (GGUF): [sergei23090/Qwen4-35B-A3B-UD-Q4_K_XL-Russian-Fix-GGUF](https://huggingface.co/sergei23090/Qwen4-35B-A3B-UD-Q4_K_XL-Russian-Fix-GGUF)
- PolyStrata (upstream engine): [simplexai-labs/PolyStrata](https://github.com/simplexai-labs/PolyStrata)
- This prebuilt engine: [sergei23090/qwen4-russian-fix-polystrata](https://github.com/sergei23090/qwen4-russian-fix-polystrata) — [release v0.1.66-sm89-sm120](https://github.com/sergei23090/qwen4-russian-fix-polystrata/releases/tag/v0.1.66-sm89-sm120)

## Download

The 190 MB executable is attached to [Releases](../../releases) as a zip archive (GitHub does not allow files over 100 MB in a normal git repository):

- `strata-poly-windows-x64-v0.1.66-sm89-sm120.zip`

After downloading, unpack and place the files into your PolyStrata checkout:

```text
<PolyStrata>\terminal\engine-poly\strata-poly.exe
<PolyStrata>\terminal\engine-poly\BUILD.json
```

(Keep a backup of the old executable if you want to roll back.)

## What is inside

| | |
| --- | --- |
| Engine | PolyStrata `strata-poly` 0.1.66 (CUDA backend) |
| CUDA architectures | `89` (sm_89), `120` (sm_120), `120a` (sm_120a kernels) |
| Compiler | NVIDIA CUDA 13.2.86 (`nvcc` build 86, the Blackwell-fixed 13.2.2 compiler) |
| Host compiler | MSVC 19.44.35222.0 (Visual Studio 2022 Community) |
| Headers / libraries | CUDA Toolkit 13.2 (`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.2`) |
| Upstream source | https://github.com/simplexai-labs/PolyStrata commit `f145c0a4f0c425ba4e3e44ed4b2c8e17cddbd2cd` |
| Engine source hash (`BUILD.json` `src`) | `8d25e3c502c39853` |
| Size | 190,530,560 bytes |
| SHA-256 | `8c8ee987d62f9cd7fe88027623b011d338ce5519b70e8939dc35922c5b9d3958` |

> CUDA 13.2.0 / 13.2.1 (`nvcc` builds below 13.2.2 / build 86) are known to produce wrong answers on `sm_120` cards (PolyStrata issues #892, #968), which is why this build uses nvcc **13.2.86**.

## Validation

- **RTX 4070 Ti Super 16 GB (`sm_89`)**: tested — Qwen4-35B-A3B UD-Q4_K_XL Russian-Fix BF16ngram loads in ~17 s (32K context, MTP enabled) and answers in Russian at ~59 tok/s on a short reply.
- **Blackwell (`sm_120` / `sm_120a`)**: compiled and verified in the binary with `cuobjdump --list-elf`; not run on physical RTX 50 hardware by the builder (no such card was available).

## License

MIT. The binary is a build of PolyStrata / Strata code; the original copyright notices are kept in [LICENSE](LICENSE).
