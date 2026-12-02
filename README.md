# AI Face Restoration (GFPGAN)

## ⚠️ PhotoCraft Companion modifié requis (obligatoire)

Ce plugin **ne fonctionne pas** avec le PhotoCraft Companion d'origine (v2.2.6 standard). Vous devez impérativement utiliser le **Companion modifié** qui inclut le support de `AiTask::FaceRestoration`.

- **Dépôt du Companion modifié** : https://github.com/mohvfx/photocraft-companion-ai-plugins
- **Téléchargement du binaire** : allez dans l'onglet **Releases** du dépôt ci-dessus, ou compilez depuis les sources.
- Sans ce Companion modifié, le plugin ne sera pas reconnu et l'exécution échouera.

---
<img width="1254" height="1254" alt="PhotoCraft _ puissance IA, liberté créative" src="https://github.com/user-attachments/assets/088089cd-6db3-47e9-af65-a11cd4be606d" />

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
