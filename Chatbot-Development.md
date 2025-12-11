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

![UML](uploads/9e34c21f564005c6d76917a39db69b25/UML.png)

**Application**

- Calculate Diabetes Risk Score 
  
  The user is ready to get tested. They go to the main calculator and enter their details: Glucose level, BMI, Age, and Blood Pressure. They hit "Calculate," and the system uses machine learning to give them a risk percentage.

- Find out BMI 

  The user can also get their BMI value using the sidebar, which auto fills into the prediction form also. 

- Risk Factor Isolation
  
  The user wants to understand why their score is high. The user can ask the bot questions to know reason of the prediction.

- Comparative Benchmarking

  Users often lack context for their medical numbers. They know their number, but not where they stand compared to the population. This use case utilizes the "Dataset Information" knowledge base to compare the user's specific inputs against the training data averages, providing immediate context.

**Voice Assistant**

- Voice-Assisted Pre-screening 

  Before a user decides to fill out a complex medical form, they often have doubts like "Is this necessary?" or "Do my symptoms matter?".

  The goal is that the Voice Assistant allows users to verbally ask about their specific anxieties (Sugar, Age, Fatigue) to validate whether they should proceed to the full prediction model. The user can also ask about dataset the model was trained on.


Flow: User asks a question -> Bot clarifies the risk factor -> Bot encourages taking the full test.

### Right-Fit Questions

This section maps the specific questions we trained the model to understand (from the training_data list) to the answers the bot gives (from the knowledge_base).

#### General Interactions

Basic conversation flow to establish who the bot is.

Topic: Greeting

    Questions: "hello", "hi", "good morning", "hey"

    Bot Answer:

        "Hello. I am ready to help you assess your health risks. You can ask me about the data or your specific symptoms."

Topic: Identity

    Questions: "who are you", "what are you", "what is your name", "are you a doctor"

    Bot Answer:

        "I am the Interactive Risk Screener. My role is to act as a diagnostic interviewer to help you calculate your probabilistic risk for Diabetes."

Topic: Capability

    Questions: "what can you do", "how do you work", "what questions can i ask", "help me"

    Bot Answer:

        "I can verify facts about the medical dataset I was trained on, or answer specific concerns about risk factors like age, sugar intake, and genetics."

#### Dataset Information

Users verifying the data source before trusting the diagnosis.

Topic: Overview

    Questions: "how big is the dataset", "how many records"

    Bot Answer:

        "I found 90,387 patient records in this dataset."

Topic: Age Stats

    Questions: "what is the average age", "how old are the patients"

    Bot Answer:

        "The average age of patients is 41.4 years old."

Topic: Diabetes Count

    Questions: "how many people have diabetes", "percentage of sick people"

    Bot Answer:

        "About 5% of the people in this list have diabetes."

Topic: BMI

    Questions: "tell me about bmi", "average weight"

    Bot Answer:

        "The average BMI is 26.3. This is considered slightly overweight."

Topic: Clinical Stats (Glucose, Heart, etc.)

    Questions: "average glucose", "blood sugar levels"

        "The average blood glucose level is 134.6."

    Questions: "high blood pressure"

        "About 6.6% of the patients have hypertension."

    Questions: "heart disease stats"

        "About 3.6% of the patients have heart disease."

    Questions: "hemoglobin level"

        "The average HbA1c level is 5.46."

    Questions: "smoking history"

        "The dataset records smoking history, categories include 'never', 'current', and 'No Info'."

#### Sarah's Questions (The Worried Millennial)

Focuses on anxiety about lifestyle and family history.

Topic: Sugar Risk

    Questions: "does eating sugar directly cause diabetes", "does sugar cause diabetes", "i eat too much sugar"

    Bot Answer:

        "High sugar intake can lead to weight gain, which is a major risk factor. However, Type 2 diabetes is complex and not caused by sugar alone."

Topic: Genetics

    Questions: "my father has diabetes is it genetic", "is it genetic", "my family has diabetes"

    Bot Answer:

        "Family history is a strong predictor. If your parents have diabetes, your risk is higher, but lifestyle changes can still protect you."

Topic: Symptoms

    Questions: "i feel tired all the time is that a sign", "i feel tired all the time", "what are the symptoms"

    Bot Answer:

        "Common symptoms include excessive thirst, frequent urination, and feeling very tired. If you feel this way, please see a doctor."

#### Robert's Questions (The Retiree)

Focuses on age, practical diet advice, and prevention.

Topic: Age Risk

    Questions: "does my age make me more likely to get sick", "am i too old", "does age matter"

    Bot Answer:

        "Risk increases as you get older, especially after age 45. However, maintaining a healthy weight helps at any age."

Topic: Diet

    Questions: "what kind of food should i be eating", "what should i eat"

    Bot Answer:

        "A balanced diet rich in fiber, vegetables, and whole grains is recommended. Avoid processed foods and sugary drinks."

Topic: Prevention

    Questions: "is it too late to prevent it", "can i prevent it"

    Bot Answer:

        "Yes! Studies show that modest weight loss and regular physical activity can prevent or delay Type 2 diabetes."