# AI-ML-Projects

A collection of hands-on **Artificial Intelligence and Machine Learning** projects built as Jupyter notebooks. Each project takes a real-world problem through the full workflow: data preparation, model building, evaluation and visualization.

## Table of Contents
- [Projects Included](#projects-included)
- [Technologies Used](#technologies-used)
- [Implementation Overview](#implementation-overview)
- [Setup Instructions](#setup-instructions)
- [Usage](#usage)
- [Repository Structure](#repository-structure)
- [Related Repositories](#related-repositories)
- [Author](#author)

## Projects Included

| Notebook | Project | What it does |
|---|---|---|
| `Car_Prediction_Price.ipynb` | Car Price Prediction | Predicts used car prices from vehicle features using regression. |
| `Facial_Recognition.ipynb` | Facial Recognition | Detects and recognizes faces using computer vision and machine learning. |
| `Tesla_Stock_Price_Forecasting_Using_LSTM.ipynb` | Tesla Stock Price Forecasting | Forecasts Tesla stock prices from historical time-series data using an LSTM deep learning model. |
| `AirBNB_Customer_Reviews_.ipynb` | Airbnb Customer Reviews Analysis | [Analyzes customer reviews using NLP, e.g. sentiment analysis] |
| `Google Pay Expense Sharing.ipynb` | Google Pay Expense Sharing | [Analyzes shared expense data, e.g. splitting and tracking expenses between users] |

> Correct the descriptions in [square brackets] to match what each notebook actually does.

## Technologies Used
- **Language:** Python
- **Environment:** Jupyter Notebook / Google Colab
- **Data handling:** Pandas, NumPy
- **Machine learning:** Scikit-learn
- **Deep learning:** TensorFlow / Keras (LSTM)
- **Computer vision:** OpenCV
- **NLP:** [e.g. NLTK, TextBlob]
- **Visualization:** Matplotlib, Seaborn

> Keep only the libraries you actually used.

## Implementation Overview
1. **Data collection and cleaning:** load the dataset, handle missing values and remove duplicates.
2. **Preprocessing:** encoding and scaling of features, text cleaning for reviews, image processing for faces and sequence windows for the LSTM.
3. **Model building:** train [regression / classification / LSTM / NLP] models depending on the problem.
4. **Evaluation:** check results with metrics such as [R², accuracy, RMSE].
5. **Visualization:** plots and charts that show the data patterns and model results.

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/isaacrich080-ctrl/AI-ML-Projects.git
   cd AI-ML-Projects
   ```
2. (Optional) Create a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```

## Usage
Open any notebook from the table above in Jupyter Notebook or Google Colab and run the cells from top to bottom. Each notebook explains its own steps, and the results appear at the end.

## Repository Structure
```
AI-ML-Projects/
├── AirBNB_Customer_Reviews_.ipynb
├── Car_Prediction_Price.ipynb
├── Facial_Recognition.ipynb
├── Google Pay Expense Sharing.ipynb
├── Tesla_Stock_Price_Forecasting_Using_LSTM.ipynb
├── requirements.txt
└── README.md
```

## Related Repositories
- [CarDekho Car Price Prediction Model](https://github.com/isaacrich080-ctrl/Cardeko-Car-Price-Prediction-Model)
- [Google Landmark Recognition](https://github.com/isaacrich080-ctrl/Google-Landmark-Recognition)
- [Tesla Autopilot Object Detection](https://github.com/isaacrich080-ctrl/Tesla-autopilot-object-detection)
- [Capstone Speech Recognition](https://github.com/isaacrich080-ctrl/Capstone-Speech-Recognition)

## Author
**P Paul Isaac Richard**
[LinkedIn](https://www.linkedin.com/in/paul-isaac-richard-49b143281) | [GitHub](https://github.com/isaacrich080-ctrl)
