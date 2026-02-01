# AWS AI and Machine Learning Services

## What are AWS AI and ML Services?

AWS provides **managed AI and Machine Learning services** that let you:

- Use **pre-trained AI APIs** without ML expertise
- Build, train, and deploy **custom ML models**
- Scale ML workloads without managing infrastructure

---

## AWS AI & ML Service Categories

| Category                      | Purpose                      | AWS Services                                                    |
| ----------------------------- | ---------------------------- | --------------------------------------------------------------- |
| AI Services                   | Ready-to-use AI APIs         | Rekognition, Comprehend, Textract, Polly, Transcribe, Translate |
| ML Platform                   | Build and deploy models      | SageMaker                                                       |
| Generative AI                 | Build GenAI apps             | Bedrock                                                         |
| ML for Data                   | Query & analyze with ML      | Athena ML, QuickSight ML                                        |
| Search & Chat                 | Search and conversational AI | Kendra, Lex                                                     |
| Forecasting & Recommendations | Predictive ML                | Forecast, Personalize                                           |
| Vision for Industry           | Industrial vision            | Lookout for Vision                                              |

---

## AI Services (Pre-Trained Models)

### Amazon Rekognition (Image & Video AI)

- Image and video analysis
- Object detection
- Facial recognition
- Content moderation

Use cases:

- Security and surveillance
- Media analysis
- Identity verification

---

### Amazon Comprehend (NLP)

- Natural Language Processing
- Sentiment analysis
- Entity recognition
- Key phrase extraction

Use cases:

- Customer feedback analysis
- Social media analysis
- Document insights

---

### Amazon Textract (Document AI)

- Extracts text, tables, and forms
- Works on scanned documents and PDFs

Use cases:

- Invoice processing
- KYC and document automation

---

### Amazon Polly (Text-to-Speech)

- Converts text to lifelike speech
- Supports multiple languages and voices

Use cases:

- Voice assistants
- Accessibility tools

---

### Amazon Transcribe (Speech-to-Text)

- Converts audio to text
- Supports real-time and batch processing

Use cases:

- Call transcription
- Media subtitling

---

### Amazon Translate

- Neural machine translation
- Language detection

Use cases:

- Multilingual apps
- Global content platforms

---

## ML Platform

### Amazon SageMaker

Amazon SageMaker is a **fully managed end-to-end ML platform**.

Key features:

- Data labeling
- Model training
- Hyperparameter tuning
- Model deployment
- Monitoring and MLOps

Use cases:

- Custom ML model development
- Large-scale training
- Production ML pipelines

---

## Generative AI

### Amazon Bedrock

Amazon Bedrock is a **fully managed service to build Generative AI applications**.

Key features:

- Access to foundation models (Anthropic, Amazon Titan, etc.)
- No infrastructure management
- Secure and scalable

Use cases:

- Chatbots
- Content generation
- Code assistance
- Summarization

---

## Conversational & Search AI

### Amazon Lex

- Build chatbots and voice bots
- Uses NLP and ASR
- Integrates with Lambda

Use cases:

- Customer support bots
- IVR systems

---

### Amazon Kendra

- Intelligent enterprise search
- Uses ML-powered ranking

Use cases:

- Document search
- Knowledge management

---

## Industry-Specific AI Services

### Amazon Forecast

- Time-series forecasting
- Demand prediction
- Uses ML automatically

Use cases:

- Inventory planning
- Sales forecasting

---

### Amazon Personalize

- Real-time recommendations
- Similar to Amazon.com recommendations

Use cases:

- Product recommendations
- Content personalization

---

### Amazon Lookout for Vision

- Detects defects using computer vision
- No ML expertise required

Use cases:

- Manufacturing quality control

---

## Analytics + ML

### Athena ML

- Run SQL queries with ML inference
- No model building required

---

### QuickSight ML

- ML-powered BI insights
- Anomaly detection
- Forecasting

---

## High-Level Comparison

| Service     | Category       | ML Knowledge Needed | Serverless | Typical Use       |
| ----------- | -------------- | ------------------- | ---------- | ----------------- |
| Rekognition | Vision AI      | No                  | Yes        | Image analysis    |
| Comprehend  | NLP            | No                  | Yes        | Text insights     |
| Textract    | Document AI    | No                  | Yes        | OCR               |
| Polly       | Speech         | No                  | Yes        | TTS               |
| Transcribe  | Speech         | No                  | Yes        | STT               |
| Translate   | Language       | No                  | Yes        | Translation       |
| SageMaker   | ML Platform    | Yes                 | No         | Custom ML         |
| Bedrock     | Generative AI  | Low                 | Yes        | GenAI apps        |
| Lex         | Chatbots       | Low                 | Yes        | Conversational AI |
| Forecast    | Prediction     | No                  | Yes        | Forecasting       |
| Personalize | Recommendation | No                  | Yes        | Recommendations   |

---

## 10. Exam Memory Hooks 🧠

- **No ML knowledge?** → AI Services
- **Custom models?** → SageMaker
- **GenAI apps?** → Bedrock
- **Chatbots?** → Lex
- **Recommendations?** → Personalize
- **Forecasting?** → Forecast

---

## 11. Common Exam Traps

- Using SageMaker when **pre-trained AI service exists**
- Confusing **Lex** with **Kendra**
- Thinking **Bedrock requires model training** ❌

---
