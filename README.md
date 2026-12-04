# Machine-Learning-in-Predicting-Insurance-Premiums
A university module project exploring and comparing multiple machine learning algorithms to predict vehicle insurance premium costs.
---
## ⚙️ How to Run
For a quick and minimal setup, this notebook is designed to run in [Google Colab](https://colab.research.google.com/). <br>
Due to the large size of the dataset (>25mb), it cannot be uploaded to the repository directly. You must access this through the kaggle link provided.

### 🐍 Jupyter Notebook (.ipynb)
1. Download the `.ipynb` file from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File > Upload Notebook** and choose the downloaded `.ipynb` file.

### 💾 Dataset Setup
1. Download the CSV Dataset from [Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/vehicle-insurance-data/data).  (Note: Ensure to download the 2011-2014 dataset called `motor_data11-14lats.csv`)
2. Upload the dataset file to your [Google Drive](https://drive.google.com/).
3. Create the following folder structure under your main **Google Drive**:
   - `CMP6202/`
     - `datasets/`
       - `UmHu/`
4. Place your CSV file inside the `UmHu` folder and verify that the file path matches:
   `/content/drive/MyDrive/CMP6202/datasets/UmHu/motor_data11-14lats.csv`

### 🚀 Verification
1. Mount your Google Drive and run all code cells under **PART 0 - Set Up**.
2. Ensure the final code cell block outputs the correct dataset dimensions:
   ```text
   rows: 293537  columns: 16
   ```

## 🔧 Common Issues & Troubleshooting
### Dataset is not recognised by the notebook in Part 0
* **File Name:** Ensure the file is named exactly `motor_data11-14lats.csv`.
* **Directory Path:** Check that folder names match precisely (Google Drive paths are case-sensitive).
* **Account Consistency:** Ensure you are signed into the **same Google account** on both Google Colab and Google Drive.

### Code is not executing or errors are thrown
* **Execution Order:** Ensure code cells are run sequentially.
* **Runtime:** Check that the Google Colab runtime environment is set to Python 3.
* **Execution Tip:** It is often easier to use **Runtime > Run all** rather than manually executing cells one by one.

### Code is taking a long time to run
* **Free Tier Limitations:** Google Colab (especially the free tier) has resource limits. Parts 2 and 3 may take longer due to the large dataset size (~70k rows). For instance, training the Random Forest model can take upwards of 40 seconds.
