### 🐝 BeeMind: AI-Powered Honeybee Health Monitoring System  
📂 **Repository:** [https://github.com/ebelingbn-debug/BeeMind_AI_Project](https://github.com/ebelingbn-debug/BeeMind_AI_Project)  

**Author:** B. Ebeling  
**Institution:** Southern New Hampshire University  
**Date:** October 2025  

BeeMind is an AI-based hive monitoring prototype that uses acoustic analysis to detect honeybee colony health conditions.  
The model classifies hive states (Healthy, Queenless, Varroa Mite, and Deadout) from short 10-second sound clips.  
It was developed in **Google Colab** using publicly available datasets and tested against realistic recordings from real-world apiaries.  

---

### ⚙️ Features  
- AI classification using a lightweight CNN (Convolutional Neural Network).  
- Real hive sound analysis for:  
  🟢 **Healthy Hive (Queenright)**  
  🟡 **Queenless or Failed Queen**  
  🔴 **Varroa Mite Infestation**  
  ⚫ **Deadout (Colony Loss)**  
- Model achieved **training accuracy of 97%** and **test accuracy of 82.8%**.  
- Inference demo tested on individual hive clips for prediction reliability.  
- Future expansion: integrate hive temperature, humidity, and external environment data for more holistic monitoring.  

---

### 📊 Datasets Used  
- **Abdollahi, M., et al. (2024).** *UrBAN: Urban Beehive Acoustics and PheNotyping Dataset.* Federated Research Data Repository. [https://doi.org/10.20383/103.0972](https://doi.org/10.20383/103.0972)  
- **Yang, A. (2022).** *Smart Bee Colony Monitor: Clips of Beehive Sounds.* Kaggle. [https://doi.org/10.34740/KAGGLE/DSV/4451415](https://doi.org/10.34740/KAGGLE/DSV/4451415)  

---

### 🧠 Project Files  
- 📓 **Google Colab Notebook:** [https://colab.research.google.com/drive/15-OHy9wamSuys6tXaoOJE2vOu2MHgpSX](https://colab.research.google.com/drive/15-OHy9wamSuys6tXaoOJE2vOu2MHgpSX)  
- 🧾 **Report:** `BeeMind_AI_LLM_Project.docx` (APA-formatted report with figures and ethical review).  
- 🎧 **Audio Folders:** `Healthy`, `Queenless`, `VarroaMite`, and `Deadout` (10-second .wav clips).  

---

### 🚀 How to Run This Notebook  

**Requirements:**  
- A Google account (for Colab access).  
- Optional: Headphones if you want to listen to example audio clips.  

**Steps:**  
1. Click the **Colab link above** to open the BeeMind notebook.  
2. When it loads, click **Runtime → Run all** to execute each cell.  
3. The notebook will:  
   - Mount your Google Drive (you may need to approve access).  
   - Load and preprocess the audio data.  
   - Train a small CNN model to classify hive sounds.  
   - Display model accuracy and a confusion matrix.  
   - Allow you to upload a single audio clip for prediction (Healthy, Queenless, Varroa Mite, or Deadout).  

**Output Examples:**  
- Training accuracy and loss graphs per epoch.  
- Confusion matrix with class precision and recall.  
- Example prediction:  
