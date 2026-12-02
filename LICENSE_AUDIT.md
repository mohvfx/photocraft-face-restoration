# License Audit — Face Restoration

## Components

- GFPGAN: Apache-2.0.
- GFPGAN ONNX export (`gfpgan14-fp16.onnx`): derived from GFPGAN; training data derives from FFHQ.
- YuNet 2026may (`yunet-2026may.onnx`): OpenCV Zoo, MIT.
- ONNX Runtime: MIT.
- PhotoCraft Companion core: project license applies.

## FFHQ

FFHQ is distributed under BY-NC-SA 4.0 / non-commercial terms. Because GFPGAN was trained on FFHQ, this plugin must be treated as non-commercial/personal use only.

## Conclusion

Do not publish a commercial version until FFHQ/GFPGAN redistribution rights are clarified or the model is replaced. The current package is suitable for personal/non-commercial use.
