# PulseGuard AI — frozen RF baseline model

Model weights for the [PulseGuard AI](https://pulseguard-ai-rust.vercel.app) live demo.
The application code lives in a separate repository; this one only hosts the frozen model file as a release asset.

| File | Size | SHA-256 |
|---|---|---|
| `rf_baseline_final.joblib` | 32,124,796 bytes | `b9dcb0863322ab6f917a124f8c95c53fa8cfd7f39b201d6ad629812b4194d002` |

Download: see the `model-rf-baseline-final-b9dcb0863322` release.

The PulseGuard build verifies the size and SHA-256 before installing the file. A joblib file is a pickle:
only load it after checking the digest above. Research demo, not a medical device.
