# Introduction

Here we describe the implementation and development of the chat bot, the personas of the users, it's use cases, and the right-fit question.

## System Personas

The system persona is the personality of the chat-bot. The interaction with the chat-bot and the application is calibrated to it.

### Interactive Risk Screener

The primary function of the bot is to act as a diagnostic interviewer. It engages the user in a survey to gather biological, lifestyle, and genetic data to calculate a probabilistic risk score for Diabetes.

## User Personas

### Worried Millennial

Name: Sarah

Demographics: Female, 28 years old, Software Developer. 

Context: Sarah has a family history of having diabetes. She is not diagnosed but is anxious about her sugar intake and sometimes feeling tired. She wants to know her risk level before visiting a doctor. 

Need: Early detection and preventative lifestyle changes.

### The Retiree

Name: Robert

Demographics: Male, 68 years old, Retired Teacher. 

Context: He struggles to understand how his diet affects his condition. He uses a tablet for reading news but finds complex apps frustrating. 

Need: Monitoring symptoms to predict and prevent diabetes.

### Use Cases:

Before a user decides to fill out a complex medical form, they often have doubts like "Is this necessary?" or "Do my symptoms matter?".

The goal is that the Voice Assistant allows users to verbally ask about their specific anxieties (Sugar, Age, Fatigue) to validate whether they should proceed to the full prediction model. The user can also ask about dataset the model was trained on.

Flow: User asks a question -> Bot clarifies the risk factor -> Bot encourages taking the full test.

### Right-Fit Questions

**Right-fit questions** are the specific queries we anticipate our User Personas will ask. The system has been trained to recognize these specific topics.

For Sarah (The Worried Millennial):

- "Does eating sugar directly cause diabetes?" (Topic: sugar_risk)

- "My father has diabetes, is it genetic?" (Topic: genetics)

- "I feel tired all the time, is that a sign?" (Topic: symptoms)

For Robert (The Retiree):

- "Does my age make me more likely to get sick?" (Topic: age_risk)

- "What kind of food should I be eating?" (Topic: diet)

- "Is it too late to prevent it?" (Topic: prevention)

In general cases about the dataset:

- "how big is the dataset" (Topic: overview)

- "how many records" (Topic: overview)

- "what is the average age" (Topic: age)

- "how old are the patients" (Topic: age)

- "how many people have diabetes" (Topic: diabetes_count)

- "percentage of sick people" (Topic: diabetes_count)

- "tell me about bmi" (Topic: bmi)

- "average weight" (Topic: bmi)

- "average glucose" (Topic: glucose)

- "blood sugar levels" (Topic: glucose)

- "high blood pressure" (Topic: hypertension)

- "heart disease stats" (Topic: heart_disease)

- "hemoglobin level" (Topic: hba1c)

- "smoking history" (Topic: smoking)