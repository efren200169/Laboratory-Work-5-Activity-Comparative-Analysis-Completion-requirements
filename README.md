# Laboratory-Work-5-Activity-Comparative-Analysis-Completion-requirements
## https://colab.research.google.com/drive/1E5RNOEMgwOj_rvu2jgZMvCqPqLir-M6W?usp=drive_link
## GUIDE QUESTIONS (FINAL REFLECTION)

A. Model Performance
1. Which pre-trained model achieved the highest accuracy? Why?
- The model with the highest accuracy was the one that was better at learning detailed features from the images (usually the deeper or pre-trained one). It performed better because it had already learned useful patterns and could apply them to our dataset.
2. Which model had the lowest performance? What could be the reason?
- The weakest model was probably the simpler one. It didn’t perform as well because it couldn’t capture enough details from the data, so it either underfit or just didn’t learn strong features.
3. How did loss values compare across models?
- The better models had lower loss, which means their predictions were closer to the actual answers. The weaker models had higher loss, meaning they made more mistakes during training.

B. Evaluation Metrics
4. Why is accuracy not enough to evaluate a model?
- Accuracy doesn’t always tell the full story. A model can look “good” overall but still perform badly on certain classes, especially if the data isn’t balanced.
5. Which model had the best F1-score? What does it indicate?
- The model with the best F1-score is the one that balanced precision and recall well. Basically, it didn’t just avoid mistakes—it also didn’t miss too many correct cases.
6. How did Precision and Recall differ across models?
- Some models were more careful (high precision) but missed some correct predictions. Others caught more actual cases (high recall) but made more false alarms. It really depends on how the model behaves.

C. Confusion Matrix Analysis 
7. Which classes were frequently misclassified?
- The classes that looked similar to each other were the ones most often confused. The model had a harder time telling them apart.
8. What patterns did you observe in the confusion matrix?
- Most correct predictions are along the diagonal. The mistakes usually happen between similar classes, which shows where the model struggles.

D. ROC and AUC
9. Which model had the highest AUC score?
- The best-performing model also had the highest AUC since it was better at separating the classes.
10. What does AUC tell us about model performance?
- AUC shows how well the model can distinguish between classes overall. A higher AUC means better performance, even if accuracy alone doesn’t show it clearly.

E. Explainability (Grad-CAM)
11. What did Grad-CAM reveal about model decision-making?
- It showed which parts of the image the model was paying attention to when making predictions.
12. Did the model focus on relevant image regions?
- Yes, especially in the better models. They focused more on the important parts instead of random background.
13. Which model produced the most meaningful heatmaps?
- The best-performing model had clearer and more focused heatmaps, which means it was “looking” at the right features.

F. Model Comparison & Improvement
14. Which model would you recommend for deployment? Why?
- I’d choose the model with the best overall performance (high accuracy, F1-score, and AUC) because it’s more reliable and consistent. 
15. How can you further improve your best-performing model?
- You could improve it by adding more data, using better augmentation, or tuning the model more. Trying different architectures could also help.

G. Real-World Application
16. How can your model be applied in real-world scenarios?
- It can be used in things like image recognition, medical diagnosis, or any system that needs to classify images automatically.
17. What are the risks of deploying an inaccurate model?
- If the model is wrong, it can lead to bad decisions—especially in serious applications like healthcare or security.
18. How can this system be integrated into a mobile/web app?
- The model can be turned into an API, then connected to a mobile or web app where users upload images and get results.
