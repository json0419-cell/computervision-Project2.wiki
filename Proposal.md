# Section 1: Goal Statement

***GOAL: Identification of spoiled or rotten food in residential and commercial refrigerators.*** 

The identification of spoiled or rotten food in residential and commercial refrigerators has significant implications for public health and food safety. Early and accurate detection of food spoilage can reduce the risk of foodborne illnesses which remains a major worldwide health concern. In commercial settings such as restaurants, grocery stores, and institutional kitchens, ensuring compliance with regulatory standards like the FDA Food Code or HACCP guidelines depends heavily on maintaining safe food storage conditions. A reliable spoilage detection system could help prevent violations, reduce food waste, and enhance consumer trust. From a commercial perspective, this technology could be integrated into smart appliances or monitoring systems, offering competitive advantages for manufacturers and operators through improved safety, reduced liability, and operational cost savings.

## Section 1.1 Input

The following image is a residential refrigerator containing food items in various stages of decay. 

<img width="749" height="749" alt="image" src="https://github.com/user-attachments/assets/a7bf7c4a-ee42-4a4d-8230-874f37a52ea5" />

#### The system will operate under controlled visual and environmental conditions to ensure accurate detection of food spoilage and label reading.

1. #### **Lighting Conditions** 

   * #### The environment should have **good, uniform lighting**, minimizing shadows and glare.

   * #### **Color temperature:** Between 4000–6000K (neutral white) for consistent color detection.

   * #### Avoid flickering or variable lighting sources (e.g., open refrigerator doors or moving light). 

2. #### **Camera Orientation & Object Placement** 

   * #### Food items or packages should lie **flat relative to the camera plane**, with orientation within **±10°** of perpendicular.

   * #### The box or package should not be rotated more than **±10° horizontally**.

   * #### All relevant surfaces (labels, textures, etc.) should be **fully visible and unobstructed**. 

3. #### **Surface and Packaging Requirements** 

   * #### Surfaces should be **clean and dry**, avoiding reflections from plastic or glass that could obscure details.

   * #### Items should not be overlapping unless the detection algorithm is trained for occlusion handling. 

4. #### **Environmental Stability** 

   * #### Temperature and humidity levels consistent with **typical refrigerator conditions (1–5°C, 30–50% RH)**.

   * #### No condensation or frost on packaging during image capture.

## Section 1.2 Output

<img width="754" height="754" alt="image" src="https://github.com/user-attachments/assets/5a598172-38d7-42d2-b57b-a540b11645d3" />

In this scenario, a smartphone camera captures a live image of stored produce, and a trained deep learning model—typically a convolutional neural network (CNN) or transformer-based vision model such as YOLOv8 or DETR—processes the image to identify food items and assess their freshness. Bounding boxes are drawn around detected items (e.g., banana, lettuce, pepper, strawberry), each labeled with a confidence score representing the model’s certainty about the object type (e.g., “banana: 98.6%”) and an additional classification score indicating the likelihood of spoilage (e.g., “rotten: 53.4%” or “fresh: 61.8%”).

# Section 2: Development Platform and Target AVD and Device

The system targets Android API level 26 (Android 8.0) and is developed in Android Studio using OpenCV 4.9.0 for image processing and YOLOv11 for on-device spoiled-food detection. The application is tested on Pixel 6\.

The project is developed using Android Studio (API Level 26) as the main platform, integrated with Google Cloud Services for AI processing.

We use the Colab + API approach to make data analysis and system extension easier; essentially, it is still cloud-based training. This workflow allows scalable fine-tuning, efficient experimentation, and seamless communication between the mobile interface and the cloud backend.

# Section 3: Algorithms

<img width="932" height="644" alt="image" src="https://github.com/user-attachments/assets/6fae5407-4870-4d48-bda2-3336e5b4e997" />

## 3.1 Overview

Our proposed algorithm has several stages. These include: (1) capturing frames from a smartphone camera, (2) detecting food items with a fast object detector, (3) estimation of a *fresh vs. spoiled* score for each detected item, (4) tracking objects across frames and smooths predictions, and (5) render bounding boxes with two labels per box: the item class with confidence (e.g., “banana: 98.6%”) and a freshness status with probability (e.g., “rotten: 53.4%”). The detector will be a mobile-friendly model (e.g., YOLOv8-nano) and the freshness head will be either a small classifier attached to the detector (multi-task) or a lightweight classifier running on the cropped detections. The app runs on-device using TensorFlow Lite or ONNX Runtime Mobile for low latency.

## 3.2 Frame Acquisition & Pre-Processing

**Goal.** Stabilize inputs and normalize color so freshness cues (bruising, browning, mold) are consistent under refrigerator lighting.

**Methods.**

* Camera stream at 30 FPS with exposure/white-balance locked when possible.  
  Resize to the detector’s native input (e.g., 640×640 for YOLO family) and normalize.  
* Convert a copy of the frame to HSV and/or Lab to compute auxiliary color features (used later for freshness heuristics and data augmentation). Implemented with OpenCV `cvtColor`. [OpenCV+1](https://docs.opencv.org/3.4/d8/d01/group__imgproc__color__conversions.html?utm_source=chatgpt.com)

## 3.3 Object Detection (Food Item Bounding Boxes)

**Option A — YOLOv8-nano/small.** A one-stage detector offering strong speed/accuracy trade-offs and easy export to TFLite/ONNX. Trained (or fine-tuned) on a custom “fridge foods” dataset with classes like banana, lettuce, strawberry, pepper, tomato, leftover-container, etc. [Ultralytics Docs+1](https://docs.ultralytics.com/models/yolov8/?utm_source=chatgpt.com)

**Option B — DETR/Deformable DETR.** Transformer-based set prediction detectors (anchor-free, NMS-free in original DETR) that can also be fine-tuned. These are heavier; we’d only consider mobile-optimized variants if accuracy needs dominate. [arXiv+2ECVA+2](https://arxiv.org/abs/2005.12872?utm_source=chatgpt.com)

**Training Notes.**

* Augmentations: brightness/contrast jitter, color temperature shifts (simulate warm/cool LEDs), slight blur/ISO noise to mimic condensation.  
* Metrics: mAP@.5:.95 for detection; per-class precision/recall.  
* Export: to TFLite (via TF Hub/Model Maker or converter) or to ONNX and run with ONNX Runtime Mobile. [Google for Developers+1](https://developers.google.com/codelabs/tflite-object-detection-android?utm_source=chatgpt.com)

## 3.4 Freshness/Spoilage Estimation

**Goal.** For each detection, estimate `P(fresh)` and `P(spoiled) = 1 − P(fresh)`; optionally add a continuous “freshness score.”

**Two practical designs:**

1. **Multi-task detector:** Add a small classification head on each detection embedding to predict freshness (binary or 3-way: fresh / borderline / spoiled).  
   **Two-stage head:** Crop each detection and run a tiny classifier (MobileNet/EfficientNet-Lite) on the crop.

**Signals used.**

* **Learned appearance** from RGB (or YUV) crops via the classifier.  
* **Auxiliary color/texture features** (computed with OpenCV) to stabilize learning under limited data: median a\* channel (Lab) for browning, hue histogram modes for mold discoloration, simple texture descriptors (GLCM/LBP) as optional features. OpenCV utilities: color conversion and histogram backprojection if we want to localize suspect regions for weak supervision or explainability. [OpenCV+2OpenCV+2](https://docs.opencv.org/3.4/d8/d01/group__imgproc__color__conversions.html?utm_source=chatgpt.com)

**Training data.** Curate images of the same item across freshness stages (fresh → overripe → spoiled), under varied lighting and shelf positions. Use class-balanced sampling and label smoothing to handle subjective boundaries.

## 3.5 Multi-Object Tracking & Temporal Smoothing

**Why.** Frame-to-frame jitter makes the UI flicker. We associate boxes across frames to keep stable identities (ID1: banana, ID2: peppers …) and smooth freshness probabilities over short windows.

**Algorithms.**

* **Tracker:** DeepSORT or ByteTrack on top of detector outputs. DeepSORT adds appearance embeddings; ByteTrack associates even low-score detections to improve stability.  
* **Smoothing:** Exponential Moving Average on freshness scores per track; optional Kalman filtering on box positions. [arXiv+3arXiv+3GitHub+3](https://arxiv.org/abs/1703.07402?utm_source=chatgpt.com)

## 3.6 On-Device Inference & Optimization

**Runtimes:**

* **TensorFlow Lite**: reference Android sample for streaming object detection (EfficientDet-Lite), GPU delegate where available.  
* **ONNX Runtime Mobile**: small binary with NNAPI/GPU bindings; easy path if training in PyTorch and exporting to ONNX. [GitHub+3GitHub+3Google for Developers+3](https://github.com/tensorflow/examples/blob/master/lite/examples/object_detection/android/README.md?utm_source=chatgpt.com)

**Optimizations:**

* Post-training **quantization** (INT8/FP16) and operator fusions.  
* Dynamic input batching \= 1; use smaller models (nano/tiny) for consistent 20–30 FPS on mid-range phones.

## 3.7 UI Rendering (Overlay)

**Behavior.** For each tracked object, draw:

* **Top line:** `<class>: <detector confidence>%` (e.g., `banana: 98.6%`).  
* **Second line:** `fresh <p>%` or `rotten <p>%` based on the higher class probability (e.g., `rotten 53.4%`).  
   Colors can be neutral to avoid bias; warning icons appear when `P(spoiled)` exceeds a threshold. The overlay is latency-aware (draw after NN returns), and labels are debounced using temporal smoothing.

# Section 4: GUI Interface


<p align="center">
  <img src="https://github.com/user-attachments/assets/3e6c2085-265d-40a6-9317-8e358a54b8e2" width="30%">
  <img src="https://github.com/user-attachments/assets/d351f52e-7be6-4095-a311-b6bc87097998" width="30%">
  <img src="https://github.com/user-attachments/assets/51b41979-56e1-4f72-a21d-868080f2858e" width="30%">
</p>




The user would be able to use their device’s camera or use an existing image to use for processing images of food. Once the user has given an image of the food, be it from their camera or static image, the application would provide the results, indicating which foods have been detected and their levels of freshness, providing insight on how long each piece of foodstuff will last or if it has already spoiled.

# Section 5: Gemini Fine-Tuning

**Why Gemini Fine-Tuning**

* Lower engineering cost: Fine-tuning requires less code and avoids version/dependency issues, giving a smoother workflow and more-stable results.

* Cloud training: We use a Colab + Vertex AI API pipeline for convenient cloud-based fine-tuning and evaluation.

* Second-stage inference with Gemini: YOLO handles object detection; cropped images and metadata are then sent to the fine-tuned Gemini model for regression-style freshness scoring and reasoning.

**Dataset Preparation**

Each sample pairs an image with a continuous freshness score (0–1) and a short explanation.
We store the data as JSON Lines (JSONL) in Google Cloud Storage for Vertex AI training.

```json
{
  "input_text": "Given the image of a lettuce (gs://bucket/crops/lettuce_001.jpg), output JSON with fields: fresh_score (0-1), grade {Fresh|SlightlySpoiled|Spoiled}, rationale (short).",
  "output_text": "{\"fresh_score\":0.93,\"grade\":\"Fresh\",\"rationale\":\"Leaves crisp, color vibrant, no dark spots; purchase 2 days ago.\"}"
}
```

**Label tiers**

* 0.7 – 1.0 → Fresh 

* 0.4 – 0.7 → Slightly Spoiled 

* 0.0 – 0.4 → Spoiled

We split data into train/validation/test (70/15/15) and ensure diversity across lighting, angle, and time conditions.

**Launching Fine-Tuning with Vertex AI (Colab Example)**


```python
# pip install google-cloud-aiplatform
from google.cloud import aiplatform

PROJECT_ID = "your-project"
LOCATION = "us-central1"
aiplatform.init(project=PROJECT_ID, location=LOCATION)

base_model = "gemini-2.5-flash"
training_data_uri = "gs://your-bucket/datasets/freshness_train.jsonl"
validation_data_uri = "gs://your-bucket/datasets/freshness_valid.jsonl"

tuned_model = aiplatform.TuningJob.run(
    display_name="freshness-sft-gemini-25-flash",
    source_model=base_model,
    train_dataset=training_data_uri,
    validation_dataset=validation_data_uri,
)

print("Tuned model:", tuned_model.resource_name)

```


After training, Vertex AI reports validation metrics and registers the model for deployment or API calls.

**Second-Stage Inference with the Fine-Tuned Model**

YOLO detects and crops objects. Each crop is sent to Gemini for structured freshness evaluation:

`from google.cloud import aiplatform
from vertexai.preview.generative_models import GenerativeModel

model = GenerativeModel("projects/xxx/locations/us-central1/models/<tuned-model-id>")

prompt = """You are a food freshness estimator.
Given an image path and metadata, output JSON with:
fresh_score(0–1), grade {Fresh|SlightlySpoiled|Spoiled}, rationale (<=30 words).
Image: gs://your-bucket/crops/pepper_023.jpg
ShotDate: 2025-10-15
"""

resp = model.generate_content(prompt)
print(resp.candidates[0].content.parts[0].text)
`

**Evaluation Criteria**

**Quantitative metrics**

* MAE and RMSE for score accuracy (lower = better)

* Accuracy and F1 after mapping scores to grade labels

* Pearson/Spearman correlation with human labels

* Variance across repeated runs (stability)

* Subset tests for lighting and angle robustness

**Qualitative metrics**

* Consistent structured JSON output

* Concise rationale explaining visible features (color, texture, spots)

* Improved handling of borderline cases (e.g., slightly spoiled items)

* Reduced code and dependency complexity vs. custom models

**Expected Outcome**

Fine-tuning Gemini yields higher-quality, more-consistent freshness predictions with less engineering effort. The approach demonstrates better alignment emphasis on accuracy and explainability.


<img width="1209" height="680" alt="foodDetector" src="https://github.com/user-attachments/assets/c4e65f9c-322e-4620-a5bb-5ee645642f09" />


