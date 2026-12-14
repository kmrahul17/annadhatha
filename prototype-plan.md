# Annadhatha — Paddy Prototype Plan

> AI for the hands that feed the nation.

## 1. Prototype Overview

Annadhatha is an AI-powered agricultural companion designed to help farmers understand crop conditions and make informed farming decisions.

The initial prototype will focus on **Paddy (Rice)** cultivation.

Instead of attempting to support every crop and agricultural problem, this prototype will demonstrate a focused set of capabilities using smartphone-based image capture, AI-assisted crop analysis and contextual guidance.

## 2. Core Features

### 2.1 AI-Based Paddy Crop Analysis
- Allow farmers to capture or upload paddy crop photographs.
- Analyse supported visible crop symptoms.
- Identify possible crop conditions using a computer vision model.
- Display the predicted condition with a confidence indicator.
- Communicate uncertainty when the model cannot make a reliable prediction.

### 2.2 Farmer-Friendly AI Assistant
- Allow farmers to ask questions about their crops.
- Support voice and text interaction.
- Provide simple explanations in supported languages.
- Use trusted agricultural references to ground responses.

### 2.3 Context-Aware Guidance
- Use approximate GPS location for relevant agricultural context.
- Integrate weather information where available.
- Prioritise preventive practices and integrated pest management.
- Provide responsible, reference-backed recommendations.

### 2.4 HarvestWindow
- Allow farmers to save photographs of their paddy crops over time.
- Maintain a dated history of crop observations.
- Compare visual changes across photographs.
- Explore maturity progression and estimate a potential harvest period.

HarvestWindow will initially be an experimental feature. Its estimates must be validated against crop-specific agricultural guidance and actual field observations.

## 3. Proposed Technology Stack

| Component | Technology |
|---|---|
| Mobile application | React Native |
| Backend | Python, FastAPI |
| Computer vision | PyTorch |
| Image processing | OpenCV |
| Language AI | Multilingual LLM |
| Database | MongoDB |
| Weather information | Weather API |
| Location | Smartphone GPS |

These are proposed technologies and may be adjusted during implementation.

## 4. Proposed AI Workflow

1. Farmer captures a paddy crop photograph.
2. Image is preprocessed for model analysis.
3. Computer vision model analyses supported crop conditions.
4. Model returns possible findings and confidence.
5. Relevant agricultural information is retrieved.
6. Contextual guidance is generated and presented to the farmer.
7. Observation is saved for future comparison.

## 5. Prototype Development Roadmap

### Phase 1 — Research and Data Collection
- Identify suitable public paddy crop image datasets.
- Study common paddy crop conditions and their visible symptoms.
- Identify reliable agricultural reference sources.
- Define the initial conditions the model will support.

### Phase 2 — Computer Vision
- Prepare and clean the selected image dataset.
- Explore a pretrained image classification model.
- Fine-tune and evaluate the model.
- Test predictions using images not included in training.
- Implement uncertainty handling for unreliable predictions.

### Phase 3 — Backend and AI Assistant
- Develop FastAPI endpoints for image submission and prediction.
- Integrate the computer vision model.
- Add an agricultural reference retrieval component.
- Develop a simple question-and-answer interface.

### Phase 4 — Mobile Experience
- Build a simple farmer-friendly mobile interface.
- Integrate camera and image upload.
- Add voice and text interaction.
- Display crop analysis and guidance.
- Add GPS and weather context where available.

### Phase 5 — HarvestWindow and Validation
- Implement dated crop observation storage.
- Compare repeated crop photographs.
- Explore maturity progression estimation.
- Validate the experience with agricultural references and, where possible, field observations.

## 6. Initial Demonstration Scope

The first working demonstration will aim to show:

1. A farmer captures a paddy crop photograph.
2. The AI model analyses a supported crop condition.
3. The app displays a possible finding and confidence.
4. The farmer receives understandable next-step guidance.
5. The observation is saved.
6. Previous observations can be viewed to demonstrate the foundation of HarvestWindow.

## 7. Responsible AI and Limitations

- AI predictions are indicators, not confirmed agricultural diagnoses.
- Model performance will depend on image quality and dataset coverage.
- Recommendations must be grounded in reliable agricultural references.
- Chemical crop-protection guidance requires verified crop-specific information and safety instructions.
- Uncertain predictions should be communicated clearly.
- Farmers should be directed to qualified agricultural experts when the system cannot provide reliable guidance.

## 8. Expected Outcome

The goal is to develop a focused, working Paddy AI prototype that demonstrates how smartphone capabilities and artificial intelligence can make agricultural information more accessible.

The initial prototype will serve as the foundation for expanding Annadhatha to additional crops and agricultural use cases.

---

**Project:** Annadhatha  
**Initial Crop:** Paddy (Rice)  
**Stage:** Prototype planning  
**Focus:** AI-assisted crop analysis, farmer guidance and maturity tracking
