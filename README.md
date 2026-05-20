# 🌱 Laboratory Work 5 — Comparative Analysis of Pre-trained CNN Models
### Plant Species Image Classification using Transfer Learning

---
.[heres my google colab](https://colab.research.google.com/drive/1E5RNOEMgwOj_rvu2jgZMvCqPqLir-M6W?usp=drive_link)

## 📁 Project Overview

This project compares three pre-trained CNN models fine-tuned on a custom dataset of **20 legume/bean plant species** to evaluate which model best performs multi-class image classification. The models were evaluated using accuracy, loss, precision, recall, F1-score, confusion matrix, ROC curve, AUC score, and Grad-CAM explainability.

---

## 📂 Dataset Summary

| Parameter | Value |
|-----------|-------|
| **Total Images** | 5,606 |
| **Total Classes** | 20 |
| **Training Set** | 4,485 images (80%) |
| **Validation Set** | 1,121 images (20%) |
| **Image Size** | 224 × 224 px |
| **Batch Size** | 32 |

**Classes:** Adzuki beans, Bambara groundnuts, Black beans, Black-eyed peas, Chickpeas Garbanzo, Cowpeas Vigna, Fava beans, Green peas, Hyacinth beans, Kidney beans, Lentils Lens, Lima beans, Mung beans, Navy beans, Peanuts Arachis, Pigeon peas, Pinto beans, Soybeans Glycine, Split peas, Winged beans

---

## ⚙️ Models & Training Configuration

| Setting | Value |
|---------|-------|
| **Pre-trained Models** | MobileNetV2, EfficientNetB0, ResNet50 |
| **Optimizer** | Adam (lr = 0.0001) |
| **Loss Function** | SparseCategoricalCrossentropy (from_logits=True) |
| **Epochs** | 10 (with EarlyStopping, patience=3) |
| **Transfer Learning** | Base frozen (trainable = False) |
| **Head Architecture** | Rescaling → Base → GlobalAveragePooling2D → Dense(128, ReLU) → Dropout(0.5) → Dense(20) |

---

## 📊 PART 12: Performance Comparison Table

| Model | Train Accuracy | Train Loss | Test (Val) Accuracy | Test (Val) Loss | Precision | Recall | F1-Score | ROC AUC |
|---|---|---|---|---|---|---|---|---|
| **Pre-trained Model 1 — MobileNetV2** | 0.7996 | 0.7882 | 0.8483 | 0.6694 | 0.86 | 0.85 | 0.85 | 0.9245 |
| **Pre-trained Model 2 — EfficientNetB0** | 0.0573 | 2.9698 | 0.0473 | 2.9662 | 0.00 | 0.05 | 0.00 | 0.4555 |
| **Pre-trained Model 3 — ResNet50** | 0.0943 | 2.9000 | 0.1356 | 2.8705 | 0.03 | 0.08 | 0.04 | 0.5655 |
| **Teachable Machine** | N/A | N/A | ~0.80 | N/A | ~0.82 | ~0.80 | ~0.81 | N/A |
| **Your 1st Model (Custom CNN — LW3)** | 0.9498 | 0.1134 | 0.8778 | 0.5426 | N/A | N/A | N/A | N/A |
| **Your 2nd Model (CNN + Dropout — LW3)** | 0.7204 | 0.8918 | 0.7413 | 1.0237 | N/A | N/A | N/A | N/A |
| **Your 3rd Model — The Good Model (LW4)** | 0.4256 | 1.8871 | 0.5156 | 1.7038 | 0.76 | 0.74 | 0.74 | ~0.92 |

---

## 📋 Per-Class Metrics (MobileNetV2 — Best Model)

| Class | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| Adzuki beans | 0.93 | 0.91 | 0.92 | 47 |
| Bambara groundnuts | 0.91 | 0.70 | 0.79 | 44 |
| Black beans | 0.62 | 0.74 | 0.67 | 53 |
| Black-eyed peas | 0.84 | 0.93 | 0.89 | 46 |
| Chickpeas Garbanzo | 0.90 | 0.78 | 0.83 | 55 |
| Cowpeas Vigna | 0.00 | 0.00 | 0.00 | 0 |
| Fava beans | 0.96 | 0.81 | 0.88 | 64 |
| Green peas | 0.92 | 0.80 | 0.86 | 75 |
| Hyacinth beans | 0.90 | 1.00 | 0.95 | 63 |
| Kidney beans | 0.82 | 0.94 | 0.88 | 64 |
| Lentils Lens | 0.77 | 0.88 | 0.82 | 60 |
| Lima beans | 0.82 | 0.81 | 0.82 | 58 |
| Mung beans | 0.94 | 0.73 | 0.82 | 67 |
| Navy beans | 0.79 | 0.83 | 0.81 | 58 |
| Peanuts Arachis | 0.89 | 0.89 | 0.89 | 72 |
| Pigeon peas | 0.82 | 0.85 | 0.83 | 53 |
| Pinto beans | 0.88 | 0.65 | 0.75 | 55 |
| Soybeans Glycine | 0.75 | 0.84 | 0.80 | 58 |
| Split peas | 0.83 | 0.96 | 0.89 | 55 |
| Winged beans | 0.90 | 0.99 | 0.94 | 74 |
| **Weighted Avg** | **0.86** | **0.85** | **0.85** | **1121** |

---

## 🔍 GUIDE QUESTIONS — FINAL REFLECTION

---

### A. Model Performance

**1. Which pre-trained model achieved the highest accuracy? Why?**

MobileNetV2 achieved the highest accuracy at **84.83% validation accuracy** with a training accuracy of **79.96%**. This is primarily because MobileNetV2 uses depthwise separable convolutions and an inverted residual structure, making it computationally efficient while retaining strong feature extraction ability. Its architecture was specifically designed for tasks where balanced speed and accuracy are needed — exactly the profile of a 20-class classification task with moderate dataset size. The ImageNet pretrained weights provided rich feature representations (edges, textures, shapes) that transferred well to legume species identification. Additionally, MobileNetV2 completed all 10 training epochs without early stopping, indicating stable and consistent learning throughout.

---

**2. Which model had the lowest performance? What could be the reason?**

EfficientNetB0 had the lowest performance with a validation accuracy of only **4.73%** — barely above random chance for a 20-class problem (1/20 = 5%). The model's early stopping triggered after just 3 epochs due to non-improving validation loss (plateau around 2.96). The core reason is an **input preprocessing mismatch**: EfficientNetB0 expects inputs pre-normalized using its own built-in preprocessing layer, not a simple 1/255 rescaling. Since the `build_model()` function prepended `layers.Rescaling(1./255)`, EfficientNetB0 effectively received incorrectly scaled input values, preventing it from leveraging its pretrained ImageNet weights. The model essentially failed to converge because the base layers were frozen and the rescaling disrupted the expected input distribution.

---

**3. How did loss values compare across models?**

MobileNetV2 showed a consistent and healthy decline in both training and validation loss across all 10 epochs — starting at ~2.91 training loss (Epoch 1) and reaching **0.7882 by Epoch 10**, with validation loss dropping from 2.33 to **0.6694**. This indicates effective learning and good generalization.

EfficientNetB0 and ResNet50 both failed to meaningfully reduce their loss values. EfficientNetB0 stalled around a training loss of **2.96–2.97** and validation loss of **2.96–2.97** across all 3 epochs before early stopping triggered. ResNet50 similarly only slightly reduced its training loss from 3.13 to **2.90** and validation loss from 2.93 to **2.87** across 3 epochs — both values still far from convergence. These high loss values confirm that neither EfficientNetB0 nor ResNet50 learned meaningful class-discriminative features under the current setup.

---

### B. Evaluation Metrics

**4. Why is accuracy not enough to evaluate a model?**

Accuracy alone is a misleading metric, particularly in multi-class settings or when class distributions are imbalanced. In this experiment, Cowpeas Vigna had **0 validation samples**, which means any accuracy score is already distorted — a model that ignores that class entirely still gets credit for all other correct predictions. EfficientNetB0, for example, achieved 5% accuracy simply by always predicting "Chickpeas Garbanzo" (the one class it collapsed to), fooling a naive accuracy metric.

Precision tells us how many of a model's positive predictions were correct. Recall tells us how many actual positives the model correctly identified. F1-score balances both. AUC-ROC measures the model's ability to distinguish between classes regardless of threshold. Together, these metrics reveal whether a model is genuinely discriminating between classes or just exploiting patterns in the distribution — something accuracy alone cannot detect.

---

**5. Which model had the best F1-score? What does it indicate?**

MobileNetV2 had the best weighted average F1-score of **0.85**. This indicates that MobileNetV2 maintained a strong and balanced performance across both precision and recall for nearly all 20 legume classes. Individual class F1-scores ranged from 0.67 (Black beans) to 0.95 (Hyacinth beans) and 0.94 (Winged beans), showing that the model was not just accurate on easy classes but was broadly effective across the diverse legume categories. The high F1-score confirms that MobileNetV2 is a reliable classifier for this dataset.

EfficientNetB0 and ResNet50 had weighted F1-scores of **0.00** and **0.04** respectively, confirming their near-complete failure to learn useful class boundaries.

---

**6. How did Precision and Recall differ across models?**

For MobileNetV2, weighted precision (0.86) was slightly higher than recall (0.85), meaning the model was slightly more conservative — when it predicted a class, it was usually right, but it occasionally missed some true instances. Individual class analysis shows interesting variation: Hyacinth beans achieved perfect recall (1.00) but lower precision (0.90), suggesting the model was biased toward predicting that class. Pinto beans had decent precision (0.88) but lower recall (0.65), meaning many Pinto Bean images were misclassified as other species (notably Black beans, visible in the confusion matrix).

EfficientNetB0 had precision of 0.00 and recall of 0.05, meaning it predicted only one class (Chickpeas Garbanzo) and that single prediction happened to be correct ~5% of the time by coincidence. ResNet50 had precision of 0.03 and recall of 0.08, showing marginally better but still fundamentally broken classification.

---

### C. Confusion Matrix Analysis

**7. Which classes were frequently misclassified?**

Based on the MobileNetV2 confusion matrix (the only model with meaningful predictions):

- **Pinto beans** were the most misclassified, with 14 out of 55 samples predicted as Black beans, achieving only 65% recall. This is likely due to the visual similarity of their mottled brown/red color pattern with black-coated beans in certain lighting conditions.
- **Bambara groundnuts** had 5 samples misclassified as Winged beans and 4 as Black-eyed peas — likely due to their round, seed-like appearance shared across species.
- **Black beans** had 5 samples misclassified as Kidney beans, which is unsurprising given both are dark-colored, shiny legumes with similar shapes.
- **Mung beans** were confused with Lentils Lens (4 samples) due to similar small, round, and green-tinted appearances.

For EfficientNetB0, every single image from all 20 classes was predicted as **Chickpeas Garbanzo**, collapsing the entire prediction space into one class. For ResNet50, predictions were similarly concentrated around a few classes (Mung beans and Lentils Lens dominated), with widespread misclassification across all 20 species.

---

**8. What patterns did you observe in the confusion matrix?**

For MobileNetV2, the confusion matrix showed a **strong diagonal pattern**, meaning most images were predicted correctly. The off-diagonal confusions were clustered among visually similar species: dark-colored beans (Black, Kidney, Pinto), small round legumes (Mung, Lentils, Navy), and pod-like legumes (Bambara, Bambara, Winged). Classes like Winged beans (73/74 correct), Hyacinth beans (63/63 correct), and Adzuki beans (43/47 correct) showed near-perfect diagonals. The Cowpeas Vigna row was entirely zero — this class had no validation samples in the split.

EfficientNetB0's confusion matrix showed an entirely vertical pattern — all predictions concentrated on the Chickpeas Garbanzo column, confirming total collapse to one class. ResNet50 showed scattered predictions with a slight bias toward Lima beans and Mung beans columns, reflecting partial but unreliable feature learning.

---

### D. ROC and AUC

**9. Which model had the highest AUC score?**

MobileNetV2 had the highest macro-average AUC score of **0.9245**. Individual class AUC values were exceptionally high: Hyacinth beans (1.00), Winged beans (1.00), Black-eyed peas (0.99), Split peas (0.99), Adzuki beans (0.98), Kidney beans (0.98), Lentils Lens (0.98), Peanuts Arachis (0.98), Pigeon peas (0.98), Soybeans Glycine (0.98), Navy beans (0.97), and Pinto beans (0.97). The only outlier was Cowpeas Vigna (AUC = 0.00) due to having no validation samples, which pulled the macro average down from its otherwise near-perfect score.

EfficientNetB0 achieved an average AUC of **0.4555** and ResNet50 achieved **0.5655** — both well below what would be considered useful discrimination ability (AUC = 0.5 is equivalent to random guessing).

---

**10. What does AUC tell us about model performance?**

AUC (Area Under the ROC Curve) measures a model's ability to distinguish between classes across all possible classification thresholds. An AUC of **1.0** means perfect discrimination; **0.5** means the model performs no better than random guessing; below 0.5 suggests the model is actively worse than random.

AUC is especially valuable in multi-class settings because it evaluates separability independent of any fixed decision threshold, making it a more robust metric than accuracy alone. For this experiment, MobileNetV2's AUC of 0.9245 confirms that even for classes it occasionally misclassified (like Pinto beans or Black beans), its probability scores were still largely well-calibrated — the correct class consistently received a higher score than incorrect classes, even if the argmax prediction was wrong. EfficientNetB0 and ResNet50's sub-0.6 AUC values confirm that their class probability scores were essentially uninformative.

---

### E. Explainability (Grad-CAM)

**11. What did Grad-CAM reveal about model decision-making?**

Grad-CAM was applied to a Split peas image (`Split peas/00194_webstaurants_eebd24897963.jpg`) across all three models.

- **MobileNetV2** produced a heatmap with activation concentrated in the **upper-center region** of the image (where the bulk of the split peas are densely packed in the bowl), indicating the model focuses on the seed texture and color patterns — the most discriminative visual features of this class.
- **EfficientNetB0** generated a heatmap with activation concentrated in a **single corner** (bottom-right), suggesting it was not meaningfully engaging with the image content. This aligns with its near-random predictions — the model had not learned class-relevant features at all.
- **ResNet50** showed a different distribution — activation spread across **edge regions and the bowl rim** rather than the seeds themselves, indicating partial feature learning but focused on background context rather than the distinguishing features of the legume.

---

**12. Did the model focus on relevant image regions?**

Only MobileNetV2 consistently focused on **relevant image regions** — specifically the area where the split pea seeds are concentrated. Its Grad-CAM overlay showed warm (red-orange) activation over the seed texture, which is indeed the correct discriminative region for classifying legume species. This means the model learned to look at the right parts of the image for the right reasons.

EfficientNetB0 did not focus on any meaningful region — its activation was essentially a single arbitrary pixel in the corner, meaning it was not processing visual content in a useful way. ResNet50 focused more on the container and edges than the seeds themselves, which explains why its predictions were unstable and scattered across classes.

---

**13. Which model produced the most meaningful heatmaps?**

**MobileNetV2** produced the most meaningful and interpretable Grad-CAM heatmaps. Its heatmap showed a coherent, spatially distributed activation pattern over the seed content of the image, with the overlay clearly highlighting the region of the bowl containing the split peas. This demonstrates that MobileNetV2 successfully learned to extract features from the correct semantic regions — making its predictions both accurate and explainable.

ResNet50's heatmap was semi-structured but focused on the wrong regions (bowl edges and background), while EfficientNetB0's heatmap was essentially noise concentrated in one corner — neither useful nor interpretable.

---

### F. Model Comparison & Improvement

**14. Which model would you recommend for deployment? Why?**

**MobileNetV2** is the strongly recommended model for deployment, based on all evaluation criteria:

- **Highest validation accuracy**: 84.83%
- **Best F1-score**: 0.85 (weighted average)
- **Highest AUC**: 0.9245
- **Meaningful Grad-CAM**: Focuses on correct image regions
- **Computational efficiency**: MobileNetV2 is the lightest of the three models (~14M parameters), making it suitable for deployment on mobile devices, edge hardware, or web APIs with limited compute resources
- **Stable convergence**: Completed all 10 epochs without early stopping and showed consistent accuracy/loss improvement

Its combination of strong predictive performance, interpretable decision-making, and low computational cost makes it the most practical choice for a real-world legume classification application.

---

**15. How can you further improve your best-performing model?**

1. **Unfreeze and fine-tune the base model** — After initial frozen transfer learning, gradually unfreeze the top layers of MobileNetV2 and train with a very low learning rate (e.g., 1e-5). This allows the pretrained features to adapt specifically to legume visual characteristics rather than staying fixed at ImageNet representations.

2. **Fix the Cowpeas Vigna class** — This class had zero validation samples, indicating a dataset split issue. Ensuring at least 40–50 validation images per class for all 20 classes would give a more complete and fair evaluation.

3. **Apply data augmentation** — Add random horizontal flip, rotation, zoom, contrast, and brightness variations during training to improve generalization, especially for lower-performing classes like Pinto beans and Black beans.

4. **Increase training epochs with learning rate scheduling** — Training for 20–30 epochs with a ReduceLROnPlateau callback would allow MobileNetV2 to refine its learned features further without overfitting.

5. **Use class weighting** — For imbalanced validation class sizes (e.g., Green peas has 75 samples while Bambara groundnuts has 44), applying `class_weight` during training helps the model not neglect minority classes.

6. **Fix EfficientNetB0 preprocessing** — If EfficientNetB0 is to be retested, remove the `Rescaling(1./255)` layer and use `tf.keras.applications.efficientnet.preprocess_input` instead, so inputs match the model's expected distribution.

---

### G. Real-World Application

**16. How can your model be applied in real-world scenarios?**

The legume classification model has direct practical applications across several domains:

- **Agriculture & farming** — Farmers and agronomists can use a mobile app to instantly identify legume species in the field or at harvest, helping with crop monitoring, yield estimation, and variety verification.
- **Food supply chain & quality control** — Processing facilities can automate legume sorting and grading systems, ensuring correct species labeling and detecting mislabeled batches before packaging.
- **Retail & consumer apps** — A smartphone app can allow consumers to scan dried beans at a market or at home to identify the species and retrieve nutritional information, recipes, or sourcing details.
- **Botanical research & education** — Researchers and students can use the model for rapid species identification in field studies or herbarium digitization projects.
- **Food security programs** — NGOs and government agencies working in food security can use the system to catalog and monitor legume crop diversity across regions.

---

**17. What are the risks of deploying an inaccurate model?**

Deploying an inaccurate model — such as EfficientNetB0 or ResNet50 from this experiment — carries significant risks:

- **Misidentification leading to food safety hazards** — Some legumes require specific preparation (e.g., raw kidney beans contain toxic lectins and must be boiled). Misclassifying kidney beans as another species could lead to dangerous undercooking.
- **Economic losses** — Incorrect species identification in commercial settings could lead to mislabeled products, regulatory fines, product recalls, and reputational damage for food companies.
- **Allergic reactions** — Some consumers are allergic to specific legumes (e.g., peanuts, soybeans). A model that misclassifies these as non-allergenic species could pose serious health risks.
- **Farmer decision-making errors** — In an agricultural advisory system, wrong species identification could lead to incorrect fertilizer, pesticide, or harvesting recommendations, affecting crop yields and profitability.
- **Erosion of trust** — A model that performs poorly (like a 5% accuracy EfficientNetB0) in a deployed application would quickly lose user trust and could damage the credibility of the broader AI system.

---

**18. How can this system be integrated into a mobile/web app?**

**Mobile App Integration (Android/iOS):**
1. Export MobileNetV2 as TensorFlow Lite (`model.export()` → `.tflite`) for on-device inference.
2. Integrate into an Android (Java/Kotlin) or iOS (Swift) app using TensorFlow Lite API.
3. The app captures an image via the camera, preprocesses it (resize to 224×224, normalize), and sends it through the model for prediction.
4. Display the predicted legume species with the confidence score and relevant information (nutrition, cooking tips, scientific name).

**Web App Integration:**
1. Convert MobileNetV2 to TensorFlow.js format using `tensorflowjs_converter`.
2. Deploy as a React or plain HTML/JS frontend where users upload images.
3. The model runs entirely in the browser — no server needed for inference.

**Backend API:**
1. Wrap the Keras model in a FastAPI or Flask REST endpoint.
2. Accept image uploads, preprocess server-side, return predicted class and probabilities as JSON.
3. Connect to a frontend (web or mobile) or integrate into existing agricultural management systems.

**Cloud Deployment:**
1. Save the model to Google Drive or export to Google Cloud Storage.
2. Serve via Google Cloud AI Platform Prediction or AWS SageMaker for scalable, production-grade inference.

---

## 🔗 Resources

| Resource | Link |
|----------|------|
| **Google Colab Notebook (LW5)** | *(https://colab.research.google.com/drive/1E5RNOEMgwOj_rvu2jgZMvCqPqLir-M6W?usp=drive_link)* |


---


*Laboratory Work 5 | Comparative Analysis of Pre-trained CNN Models | Plant Species Classification*
