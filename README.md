# 🐝 BeeMind: AI-Powered Honeybee Health Monitoring System  

📂 **Repository:** [https://github.com/ebelingbn-debug/BeeMind_AI_Project](https://github.com/ebelingbn-debug/BeeMind_AI_Project)  

**Author:** B. Ebeling  
**Institution:** Southern New Hampshire University  
**Date:** October 2025  

BeeMind is an AI-based hive monitoring prototype that uses acoustic analysis to detect honeybee colony health conditions.  
The model classifies hive states (**Healthy**, **Queenless**, **Varroa Mite**, and **Deadout**) from short 10-second sound clips.  
It was developed in **Google Colab** using publicly available datasets and tested against realistic recordings from real-world apiaries.  

---

## ⚙️ Features  
- AI classification using a lightweight CNN (Convolutional Neural Network).  
- Real hive sound analysis for:  
  🟢 **Healthy Hive (Queenright)**  
  🟡 **Queenless or Failed Queen**  
  🔴 **Varroa Mite Infestation**  
  ⚫ **Deadout (Colony Loss)**  
- Model achieved **training accuracy of 97%** and **test accuracy of 82.8%**.  
- Inference demo tested on individual hive clips for prediction reliability.  
- Future expansion: integrate hive temperature, humidity, and environmental data for better context.  

---

## 📊 Datasets Used  
- **Abdollahi, M., et al. (2024).** *UrBAN: Urban Beehive Acoustics and PheNotyping Dataset.* Federated Research Data Repository.  
  [https://doi.org/10.20383/103.0972](https://doi.org/10.20383/103.0972)  

- **Yang, A. (2022).** *Smart Bee Colony Monitor: Clips of Beehive Sounds.* Kaggle.  
  [https://doi.org/10.34740/KAGGLE/DSV/4451415](https://doi.org/10.34740/KAGGLE/DSV/4451415)  

---

## 🧠 Project Files  
- 📓 **Google Colab Notebook:** [https://colab.research.google.com/drive/15-OHy9wamSuys6tXaoOJE2vOu2MHgpSX](https://colab.research.google.com/drive/15-OHy9wamSuys6tXaoOJE2vOu2MHgpSX)  
- 🧾 **Report:** `BeeMind_AI_LLM_Project.docx` (APA-formatted report with figures and ethical review)  
- 🎧 **Audio Categories:** `Healthy`, `Queenless`, `Varroa Mite`, `Deadout`  

---

## 🚀 How to Run This Notebook  

### Requirements  
- A Google account (for Colab access).  
- Optional: Headphones to listen to sample clips.  

### Steps  
1. Click the **Colab link above** to open the BeeMind notebook.  
2. Click **Runtime → Run all** to execute each cell.  
3. The notebook will:  
   - Mount Google Drive (you may need to grant access).  
   - Load and preprocess audio data.  
   - Train the CNN model.  
   - Display accuracy and confusion matrix results.  
   - Allow you to upload a single `.wav` file to predict hive health.  

---

## 🧩 Output Examples  

### 📈 Training Performance  
![Training Performance](Epoch.jpg)

### 🔍 Model Evaluation  
![Confusion Matrix and Classification Report](Confusion%20Matrix%20and%20Classification%20Report%20.jpg)

### 🎧 Example Prediction  
![Prediction Example](Predict.jpg)

---

## 🌍 Ethical & Practical Considerations  
BeeMind prioritizes ethical, privacy-conscious, and sustainable AI practices:  
- No identifiable personal data was used.  
- Only environmental acoustic data were analyzed.  
- Dataset bias was mitigated through balancing and careful sampling.  
- Future iterations may include temperature and humidity data for more precise ecological modeling.  

---

## 🪶 License  
This project is distributed for educational and research purposes under a  
**Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)**.  

---

## 🐝 Acknowledgements  
This work builds upon the contributions of open research communities in AI and beekeeping.  
Special thanks to the UrBAN and Kaggle dataset contributors for their role in advancing eco-aware machine learning.  

---

## 📫 Contact  
For educational or collaborative inquiries, please reach out via GitHub profile or project discussion page.
