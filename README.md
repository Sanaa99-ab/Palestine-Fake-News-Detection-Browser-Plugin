# Fake News Detection Browser Plugin  
**Technical Architecture & Implementation Documentation**

## 1. Objective

The objective of this project is to transform an existing **Arabic fake news classification model** into a **practical, real-world application** accessible through a web browser plugin.

The system allows users to:
- Classify online news articles as **Fake** or **Real**
- View a **confidence score**
- Understand the decision through **Explainable AI (XAI)**

The solution is designed to be:
- Lightweight for end users
- Secure
- Scalable
- Easy to migrate from local development to Hugging Face free infrastructure

---

## 2. High-Level Architecture

The system follows a **simple frontend–backend architecture**:

- **Frontend**: Browser extension  
- **Backend**: Lightweight API gateway (FastAPI)  
- **Model Hosting**: Hugging Face (hosted model / Space)

### Architecture Flow

User visits news website --> 
Browser Extension (Frontend)
--> 
Extract article text
--> 
POST /api/analyze
--> 
Backend Gateway (Security + Validation)
--> 
Hugging Face Hosted Model (AraBERT)
--> 
Prediction + XAI
--> 
Backend formats response
--> 
Extension displays result + explanation

---

## 3. Model Selection Rationale

After evaluating multiple models, **AraBERT** was selected for production use based on:

- High performance (Accuracy ≈ 0.984, F1 ≈ 0.983)
- Strong robustness on Arabic news text
- Native support for token-level explainability
- Better generalization to real-world articles compared to RNN-based models

Although BiLSTM achieved slightly higher evaluation scores, AraBERT provides a **better balance between accuracy, explainability, and deployment practicality**.

---

## 4. Project Structure
<pre>
fake-news-plugin/                              # Root project directory
│
├── frontend/                                 # Browser extension
│   ├── manifest.json                         # Extension configuration &amp; permissions
│   ├── content.js                            # Article text extraction from web pages
│   ├── popup.html                            # Extension popup user interface
│   ├── popup.js                              # API communication and UI logic
│   ├── options.html                          # (Optional) user configuration interface
│   └── options.js                            # Configuration logic
│
├── backend/                                  # API Gateway
│   ├── app/                                  # Backend application logic
│   │   ├── main.py                           # FastAPI application entry point
│   │   ├── hf_client.py                      # Hugging Face model inference calls
│   │   ├── explain.py                        # Explainable AI (XAI) logic
│   │   ├── security.py                       # Rate limiting and input validation
│   │   └── schemas.py                        # Request and response data models
│   │
│   ├── requirements.txt                      # Python dependencies
│   └── Dockerfile                            # Deployment configuration (Hugging Face Spaces)
</pre>

---

## 5. Frontend (Browser Extension)

### Responsibilities
- Detect and extract article content from news websites
- Send cleaned article text to the backend API
- Display:
  - Verdict (Fake / Real)
  - Confidence score
  - Explainability highlights

### Article Extraction
The extension uses **Mozilla Readability** to extract:
- Article title
- Main article body

This avoids sending unnecessary page content such as ads or navigation elements.

### API Request Format

```json
POST /api/analyze
{
  "url": "https://news-site.com/article",
  "title": "عنوان الخبر",
  "text": "النص الكامل للمقال"
}
```
## 5. UI Output

The browser extension displays the following elements to the user:

- **Status badge** indicating whether the article is classified as *Fake* or *Real*
- **Confidence score** representing the model’s prediction certainty
- **Highlighted phrases** within the article text that influenced the prediction (XAI output)

---
## 6. Backend (API Gateway)

The backend acts as a **secure intermediary** between the public browser extension and the hosted machine learning model.

### Responsibilities

- Input validation (text length, format, language checks)
- Rate limiting (per IP address or API key)
- Secure management of Hugging Face access tokens
- Calling the hosted model for inference
- Running Explainable AI (XAI) computations
- Returning a stable and standardized JSON response

> **Important:**  
> The frontend never communicates directly with Hugging Face APIs. All model access is handled by the backend.

---

## 7. Model Hosting (Hugging Face)

### Hosting Strategy

- The trained model is hosted on **Hugging Face**
- The backend communicates with the model using one of the following:
  - Hugging Face **Inference API**
  - A custom **Hugging Face Space endpoint**

### Benefits

- No infrastructure management required
- Free tier available for public testing
- Easy scaling and migration to production-grade infrastructure

---

## 8. Explainable AI (XAI) Integration

### Chosen Method: Integrated Gradients

#### Reasons for Selection
- Well-suited for Transformer-based models such as AraBERT
- Produces fine-grained, token-level attribution scores
- Efficient enough for near real-time inference in a browser plugin context

### XAI Workflow

1. Compute attribution scores for each token
2. Map tokens back to character-level spans in the original text
3. Select the most influential spans
4. Return these highlights to the frontend for visualization

### Example API Response

```json
{
  "label": "fake",
  "score": 0.93,
  "highlights": [
    { "start": 120, "end": 155, "weight": 0.21 }
  ],
  "top_reasons": [
    "استخدام لغة عاطفية قوية",
    "غياب مصادر موثوقة"
  ]
}
```
### Advanced Explanations

For deeper analysis or research-oriented use cases, **SHAP** explanations can be integrated at a later stage.

---

## 9. Security Considerations

Since browser extensions are publicly accessible, all security measures are enforced **server-side**.

### Implemented Protections

- Rate limiting to prevent abuse
- Maximum text length constraints
- Request timeouts
- Backend-only storage of Hugging Face access tokens
- Optional public API keys with restricted usage quotas

---

## 10. Development & Deployment Strategy

### Phase 1: Local Development

- Backend runs locally at `http://127.0.0.1:8000`
- Browser extension points to the local API
- Enables rapid iteration and debugging

### Phase 2: Migration to Hugging Face

- Backend packaged as a Docker image
- Deployed as a **Hugging Face Docker Space**
- Only the API base URL needs to be updated in the extension

### Phase 3: Public Testing

- Extension shared in developer mode
- User feedback collected
- System performance and stability monitored

---

## 11. Future Improvements

- Multilingual support
- Source-level credibility analysis
- Article history and trust scoring
- Model ensemble strategies
- User feedback integration for continuous learning
