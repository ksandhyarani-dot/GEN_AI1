# Week 3 – Gemini API and MongoDB Monitoring

## 📌 Overview
This project demonstrates how to integrate the Google Gemini API with Python and establish a connection with MongoDB Atlas. It explores AI text generation, Gemini model selection, API configuration, and database connectivity.

## 🎯 Objectives
- Install and configure the required Python libraries.
- Securely access the Gemini API using an API key.
- Initialize the Gemini client.
- Generate AI responses using Gemini models.
- List and explore available Gemini models.
- Connect Python applications to MongoDB Atlas.
- Create a database and collection for API usage monitoring.

## 🛠️ Technologies Used
- Python
- Google Gemini API
- Google GenAI SDK
- MongoDB Atlas
- PyMongo
- Pandas
- Matplotlib
- Google Colab

## 📂 Implementation Details

### 1. Installing Required Libraries
Installed the required packages:
- `google-genai`
- `pymongo`
- `pandas`
- `matplotlib`

### 2. Gemini API Configuration
Retrieved the Gemini API key securely using Google Colab Secrets and configured the Gemini client.

### 3. AI Text Generation
Used the Gemini API to generate responses for prompts such as:
- What is Artificial Intelligence?
- Explain AI in exactly two sentences.
- Say hello in one sentence.

### 4. Gemini Model Selection
Explored the available Gemini models using the model listing functionality and selected `gemini-3.5-flash-lite` for text generation.

### 5. MongoDB Atlas Connection
Connected Python to MongoDB Atlas using PyMongo and verified the connection using the ping command.

### 6. Database and Collection Creation
Created the following database structure:

- **Database:** `GenAI_Monitoring`
- **Collection:** `api_usage_logs`

Also configured secure TLS connectivity using the Certifi certificate package.

## 📊 Expected Output
- Successful Gemini API key configuration.
- Successful Gemini client initialization.
- AI-generated text responses.
- List of available Gemini models.
- Successful MongoDB Atlas connection.
- Database and collection initialization.

## 📁 Project File
`Week3_Gemini_Monitoring.ipynb`

## 🚀 How to Run
1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Add your `GEMINI_API_KEY` in Google Colab Secrets.
4. Add your `MONGODB_URI` in Google Colab Secrets.
5. Execute the notebook cells sequentially.
6. Verify the Gemini API responses and MongoDB connection.

## 🔐 Security
- API keys are stored securely using Google Colab Secrets.
- MongoDB credentials are not hardcoded in the notebook.
- TLS is configured for secure database connectivity.

## 📝 Conclusion
This practical demonstrates the integration of Google's Gemini API with Python and MongoDB Atlas. It provides a foundation for developing AI-powered applications and storing API-related information in a database.
