# AI Face Restoration (GFPGAN)

**English:**
Restore and enhance faces in portraits and group photos using GFPGAN v1.4. The plugin detects faces with YuNet, aligns them by five landmarks, runs local ONNX inference, and blends the restored result back into the original layer. Supports multiple faces, all faces in the image, and faces inside the current selection.

## Model Weights
- yunet-2026may.onnx: https://media.githubusercontent.com/media/opencv/opencv_zoo/main/models/face_detection_yunet/face_detection_yunet_2026may.onnx
- gfpgan14-fp16.onnx: https://huggingface.co/sidkonduru/gfpgan-v1.4-onnx/resolve/main/gfpgan14-fp16.onnx?download=true

**Français:**
Restaure et améliore les visages sur les portraits et photos de groupe avec GFPGAN v1.4. Le plugin détecte les visages avec YuNet, les aligne sur cinq points de repère, exécute l'inférence ONNX localement et mélange le résultat restauré dans la couche d'origine. Prend en charge plusieurs visages, tous les visages de l'image et les visages dans la sélection actuelle.

## Liens vers les poids du modèle:
- yunet-2026may.onnx: https://media.githubusercontent.com/media/opencv/opencv_zoo/main/models/face_detection_yunet/face_detection_yunet_2026may.onnx
- gfpgan14-fp16.onnx: https://huggingface.co/sidkonduru/gfpgan-v1.4-onnx/resolve/main/gfpgan14-fp16.onnx?download=true

Non-commercial/personal use only. GFPGAN training data derives from FFHQ (BY-NC-SA 4.0).
