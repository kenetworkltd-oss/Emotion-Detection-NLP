# Emotion Detection NLP

## 1. Project Overview
A Natural Language Processing project using a pretrained DistilBERT model from Hugging Face, fine-tuned with PyTorch to classify text into six emotion categories.

The model predicts the emotion expressed in a text:

- Sadness
- Joy
- Love
- Anger
- Fear
- Surprise

The project uses PyTorch and the Hugging Face Transformers library.

## 2. Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- DistilBERT
- Scikit-learn
- Google Colab
- Git and GitHub

## 3. Dataset

The project uses the Emotion dataset from Hugging Face:

`dair-ai/emotion`

The dataset contains text samples labelled with six emotion categories.

## 4. Project Workflow

The project follows these steps:

1. Import the required libraries.
2. Load the Emotion dataset.
3. Explore and inspect the dataset.
4. Preprocess the text data.
5. Tokenize the text using the DistilBERT tokenizer.
6. Prepare the PyTorch datasets and DataLoaders.
7. Load the pretrained `distilbert-base-uncased` model.
8. Fine-tune DistilBERT for six-class emotion classification.
9. Monitor training and validation performance.
10. Save model checkpoints.
11. Evaluate the final model on the test dataset.
12. Test the model with new text samples.
13. Prepare the model for deployment.

## 5. Model Training

The pretrained DistilBERT model was fine-tuned using the Emotion dataset.

Training configuration included:

- Model: `distilbert-base-uncased`
- Framework: PyTorch
- Number of classes: 6
- Batch size: 16
- Maximum sequence length: 87
- Optimizer: AdamW
- Weight decay: 0.01

The training process monitored training loss, validation loss, and validation performance.

## 6. Checkpoint Management and Storage Challenges

Model training was performed using Google Colab, with Google Drive used for persistent storage.

During development, several checkpoint-management challenges occurred:

- Google Colab runtime disconnections interrupted training sessions.
- Training progress needed to be preserved so training could continue without starting from the beginning.
- The original model checkpoint, final model checkpoint, and fine-tuning checkpoints needed separate file paths.
- After reconnecting to Colab, the expected progress checkpoint was missing, although the original and final model files were present.
- This required checking the checkpoint directory and verifying that checkpoint files were actually saved before attempting to resume training.
- A test checkpoint was saved and verified to check whether training could resume successfully.

To reduce the risk of losing training progress, checkpoints were stored in Google Drive rather than relying only on temporary Colab runtime storage.

The project used separate paths for the different model stages:

```python
DISTILBERT_PATH
FINAL_MODEL_PATH
FINE_TUNED_DISTILBERT_PATH
BEST_FINE_TUNED_DISTILBERT_PATH
```

These paths helped distinguish the original model, final model, fine-tuned model, and best fine-tuned checkpoint.

**Important:** A saved final model is not automatically a training-progress checkpoint. Resuming training requires the appropriate checkpoint and its saved training state.

## 7. Model Evaluation

The final model was evaluated using the test dataset, which was kept separate from training and validation.

### Final Test Results

| Metric | Result |
|---|---:|
| Test Loss | 0.1938 |
| Test Accuracy | 92.70% |
| Precision | 93.21% |
| Recall | 92.70% |
| Weighted F1-Score | 92.78% |
| Correct Predictions | 1,854 / 2,000 |

### Classification Report

| Emotion | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Sadness | 0.96 | 0.97 | 0.97 |
| Joy | 0.97 | 0.92 | 0.94 |
| Love | 0.84 | 0.86 | 0.85 |
| Anger | 0.93 | 0.92 | 0.93 |
| Fear | 0.91 | 0.90 | 0.91 |
| Surprise | 0.90 | 0.87 | 0.88 |

## 8. Testing with New Text

The trained model was also tested using a new text sample:

**Input:**

"I am so happy and excited about my new achievement."

**Prediction:**

- Predicted Emotion: Joy
- Confidence: 99.91%

This demonstrated that the model could classify text outside the original test dataset.

## 9. Running the Project

### Clone the Repository

```bash
git clone https://github.com/kenetworkltd-oss/Emotion-Detection-NLP.git
```

## 10. Future Improvements

- Deploy the model using FastAPI or Streamlit.
- Build an interactive emotion detection interface.
- Improve model inference speed.
- Explore additional text classification datasets.
- Monitor model performance with new text samples.

## 11. Author

**GitHub:** [kenetworkltd-oss](https://github.com/kenetworkltd-oss)

**Repository:** [Emotion-Detection-NLP](https://github.com/kenetworkltd-oss/Emotion-Detection-NLP)
