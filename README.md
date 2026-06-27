# Zero-Shot Classification of Arabic Poems

## 1. Project Overview & Goals
**Purpose:**  
Arabic poetry is rich and diverse, but classifying poems by topic remains a challenge due to the complexity of the language and the lack of labeled data. This project aims to automatically classify Arabic poems into topics (e.g., religion, wisdom, love, satire) using Zero-Shot Learning, without the need for extensive annotated datasets.

**Goals:**
- Apply preprocessing tailored to Arabic text 
- Leverage Zero-Shot Learning to classify poems into predefined topics

**Key Deliverables:**  
- Cleaned and preprocessed Arabic poetry dataset  
- Reusable Python preprocessing module 
- Zero-Shot classification script

## 2. Project Structure

```text
ArabicPoems/
├── data/
│   ├── raw/                    # Unprocessed files
│   └── processed/              # poems datase with the final result
│
├── notebooks/                  # All experiments conducted
│
├── bin/                        # Executable files or
│
├── src/
│   ├── preprocess.py           # Preprocessing pipeline for Arabic text 
│   └── zero_shot.py            # Zero-shot classification
│
├── requirements.txt            # Dependencies for Python environment
└── README.md                   # Project overview and documentation
```


## 3. Requirements
- Python 3.9+  
- Install dependencies using:
```pip install -r requirements.txt ```

## 4. Data Documentation
**Data Sources:** 

Collections of Arabic poems stored as CSV in data/raw/.

**Data Dictionary:**
| Column   | Description                          | Type   | Notes                     |
| -------- | ------------------------------------ | ------ | ------------------------- |
| Title    | The name of the poem      | string    |               |
| Poem     | The full Arabic text of the poem                       | string |     |
| Poet     | The name of the poet who authored the poem | string |  |
**Preprocessing Steps:**
- Remove Punctuation
- Remove Special Characters
- Remove Numbers
- Remove Stopwords

## 5.Model & Classification
**Uses:** ```joeddav/xlm-roberta-large-xnli```

**Type:** ```Zero-Shot Text Classification```

**Candidate Labels:**
```
حب (Love), حكمة (Wisdom), هجاء (Satire), دين (Religion), مدح (Praise), حزن (Sadness), إلخ
```
## 6. Copyright

© 2025 Development Data Center. All rights reserved.

The complete source code, trained models, datasets, and all implementation details are the intellectual property of the Development Data Center and are maintained in a private repository. Therefore, they are not publicly available.
