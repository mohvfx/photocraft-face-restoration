# AI Face Restoration (GFPGAN)

**English:**
Restore and enhance faces in portraits and group photos using GFPGAN v1.4. The plugin detects faces with YuNet, aligns them by five landmarks, runs local ONNX inference, and blends the restored result back into the original layer. Supports multiple faces, all faces in the image, and faces inside the current selection.

## Model Weights
- yunet-2026may.onnx: https://media.githubusercontent.com/media/opencv/opencv_zoo/main/models/face_detection_yunet/face_detection_yunet_2026may.onnx
- gfpgan14-fp16.onnx: https://huggingface.co/sidkonduru/gfpgan-v1.4-onnx/resolve/main/gfpgan14-fp16.onnx?download=true

**Русский:**
Восстановление и улучшение лиц на портретах и групповых фотографиях с помощью GFPGAN v1.4. Плагин обнаруживает лица с помощью YuNet, выравнивает их по пяти ключевым точкам, выполняет локальный ONNX-инференс и смешивает результат с исходным слоем. Поддерживает несколько лиц, все лица на изображении и лица внутри текущего выделения.

## Ссылки на веса модели:
- yunet-2026may.onnx: https://media.githubusercontent.com/media/opencv/opencv_zoo/main/models/face_detection_yunet/face_detection_yunet_2026may.onnx
- gfpgan14-fp16.onnx: https://huggingface.co/sidkonduru/gfpgan-v1.4-onnx/resolve/main/gfpgan14-fp16.onnx?download=true

Non-commercial/personal use only. GFPGAN training data derives from FFHQ (BY-NC-SA 4.0).
