# ALLINONEAI

**All in One AI — 5-in-1 STEM Machine Learning Trainer**

ALLINONEAI is an interactive educational platform for students, teachers and AI beginners. It combines five machine learning studios in one colour-coded interface. Users can collect data, train models, compare results and test predictions without writing training code.

This package contains the **v1.1 Camera and HTML Update**. It includes a Python desktop launcher and a local browser launcher. Both launch the same Python-based machine learning studios.

## Five AI studios

| Studio | Input and core method | Example activity |
| --- | --- | --- |
| Image AI | Webcam or image files; HOG features and conventional classifiers | Classify a pin box and an ink pad |
| Object AI | Annotated images; pretrained YOLO with custom training | Locate both objects in one frame |
| Pose AI | Webcam; YOLO body keypoints and geometric features | Recognise Hands Up and Hands Down |
| Audio AI | Microphone recordings; MFCC and spectral features | Distinguish drum and piano sounds |
| Data AI | CSV, TSV or Excel; automated preprocessing and supervised ML | Classify motion data from an MPU6050 sensor |

## Key features

- Guided graphical interfaces for data collection, labelling, training and evaluation.
- Camera scanning, manual camera-index selection and live preview.
- Support for internal and external OpenCV-compatible webcams.
- Custom YOLO bounding-box annotation and multi-object detection.
- Personalised pose and sound classes.
- Automated tabular preprocessing, classification and regression.
- Model comparison and research-oriented graphs.
- Live webcam or microphone prediction and tabular batch prediction.
- Model saving and loading using `.joblib` or `.pt`, depending on the studio.
- Local HTML launcher powered by Flask.

## System requirements

- Windows 10 or 11 is the intended platform for the supplied batch scripts.
- 64-bit Python 3.11 is recommended by the installation script.
- Webcam for the vision studios; microphone for Audio AI.
- Sufficient RAM and disk space for datasets and model training.
- Internet access for dependency installation and initial pretrained YOLO weight downloads, if required.
- A compatible GPU may accelerate YOLO training but is not required for basic CPU-based activities.

## Installation and quick start

Download or clone the repository. Open the folder containing `Install_All_in_One_AI.bat` and the Python scripts. Keep all files together; the archive contains an `AllInOneAI_Camera_Update` folder.

### Option A: Windows batch scripts

Run these files in order:

1. `Install_All_in_One_AI.bat` — install dependencies.
2. `Verify_All_in_One_AI.bat` — check imports, module files and microphone devices.
3. `Run_All_in_One_AI.bat` — open the desktop launcher.

### Option B: Command line

From the application folder, run:

```bash
python -m venv .venv
```

Activate the environment in Windows Command Prompt:

```bat
.venv\Scripts\activate.bat
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements_all_in_one_ai.txt
python verify_all_in_one_ai.py
python all_in_one_ai_5in1_launcher.py
```

## HTML launcher

Double-click `Run_HTML_Launcher.bat`, or run:

```bash
python web_launcher/app.py
```

Open <http://127.0.0.1:8765> if the browser does not open automatically.

The browser interface supports camera scanning, camera selection, preview and studio launch. The studios themselves run as Python desktop applications. The HTML file alone does not train models. Keep the Flask server local; it is not configured for public hosting.

## Camera configuration

1. Select **Scan Cameras** to inspect indices 0–9.
2. Select the desired camera index.
3. Open the preview and confirm the physical camera.
4. Close or stop the preview before starting a vision studio.
5. Check the studio's own camera-index field before capture or live testing.

The launcher passes the selected index using `ALL_IN_ONE_AI_CAMERA_INDEX`. In v1.1, Windows camera access may fall back from DirectShow to the default OpenCV backend. This can change the physical camera associated with an index. Recheck the preview if this occurs.

## Machine learning methods

The conventional classification studios offer model comparison using applicable algorithms: Random Forest, Decision Tree, Support Vector Machine (SVM), K-Nearest Neighbours (KNN), Logistic Regression and Neural Network. Object AI uses Ultralytics YOLO. Data AI also offers regression models, including SVR and Ridge Regression.

Available evaluation outputs vary by studio. They include confusion matrices, accuracy, precision, recall, F1-score, ROC and precision–recall curves, PCA scatter plots, learning curves and feature importance. YOLO additionally reports object detection metrics such as mAP and training losses.

### Recommended workflow

```text
Collect or import data → Label / preprocess → Train models
→ Validate and compare → Test on unseen data → Save → Predict
```

For Data AI, choose the target column, review excluded columns and set the train, validation and test proportions. Save the complete preprocessing and model pipeline for later use.

## Project structure

```text
AllInOneAI_Camera_Update/
├── all_in_one_ai_5in1_launcher.py
├── personalized_image_ai_trainer_gui_v3_manual_hog.py
├── personalized_multi_object_ai_trainer_gui_v3.py
├── personalized_yolo_pose_classifier_gui.py
├── personalized_audio_classifier_gui.py
├── all_in_one_ai_data_trainer_gui.py
├── camera_utils.py
├── requirements_all_in_one_ai.txt
├── verify_all_in_one_ai.py
├── Install_All_in_One_AI.bat
├── Verify_All_in_One_AI.bat
├── Run_All_in_One_AI.bat
├── Run_HTML_Launcher.bat
├── ALL_IN_ONE_AI_WEB.html
├── web_launcher/
│   ├── app.py
│   └── templates/index.html
├── STUDENT_QUICK_START.md
├── CAMERA_UPDATE_NOTES.md
└── WEB_VERSION_README.md
```

If the application files are uploaded directly to the repository root, use the same commands from that root instead.

## Practical applications

- School AI laboratories and STEM clubs.
- Teacher demonstrations of classification and object localisation.
- Student robotics, motion-sensing and human–computer interaction prototypes.
- Musical instrument and environmental sound classification experiments.
- Sensor-data analysis for classroom engineering projects.
- Research demonstrations of model evaluation and reproducibility.

These are example applications, not claims of validated performance in every deployment environment.

## Troubleshooting and responsible use

- If installation fails, check the Python version and rerun the dependency installation.
- If a camera fails to open, stop other applications using it and check camera permissions.
- If the HTML launcher reports a missing module, ensure the complete folder structure is preserved.
- Use a writable local project directory. This v1.1 package does not establish that the later Windows folder-permission fix is included.
- Collect balanced data and keep independent examples for final evaluation. High scores on controlled datasets do not establish real-world generalisation.
- Obtain appropriate consent before recording people, especially children. Do not upload identifiable images, recordings or private datasets without permission.
- Do not load untrusted `.joblib` or `.pt` files.

## Research and acknowledgement

This project supports hands-on AI literacy and multimodal machine learning education. It accompanies the research project *All in One AI*, by Roshan Naik, Vedang Chauhan and Priyam Parikh. The associated study includes controlled technical experiments and cross-cohort educational evaluation.

## Licence

No licence file is included in the supplied v1.1 archive. The repository owner should specify the intended licence before granting redistribution or reuse rights. Third-party libraries and pretrained models retain their respective licence conditions.

## Youtube Link
https://www.youtube.com/playlist?list=PLPZuvTZKLGpU
