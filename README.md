# MediGuide - AI Health Assistant

MediGuide is a Streamlit-based AI health assistant. It uses Gemini through LangGraph and LangChain to answer health questions, calculate BMI, identify common lab values as low/normal/high, suggest an appropriate doctor specialty, and search symptom-related information on the web.

> **Disclaimer:** MediGuide provides informational support only and is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider for medical concerns.

## Features

- Conversational AI health assistant
- Multiple chat threads with SQLite-based conversation history
- BMI calculator
- Lab report analysis for:
  - Hemoglobin
  - Fasting sugar
  - Blood pressure
  - Cholesterol
  - Creatinine
  - WBC count
- Symptom web search
- Doctor specialty recommendations
- Streamed responses in the Streamlit UI

## Requirements

- Python 3.10 or newer
- A Google Gemini API key
- Internet access

## Installation

1. Clone the repository and enter the project directory:

```powershell
git clone <repository-url>
cd Health-Agent-v1-main
```

2. Create and activate a virtual environment:

```powershell
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

3. Install the dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install langchain-google-genai langchain-community duckduckgo-search
```

4. Create a `.env` file in the project root:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
```

## Running the Application

Start the Streamlit app:

```powershell
streamlit run frontend.py
```

Open the local URL shown in the terminal, usually `http://localhost:8501`.

## Using MediGuide

### Chat

Type symptoms or a health question into the chat box. The assistant can use the available tools when a calculation or lookup is needed.

### Lab Report Values

Use the **Lab Report Values** form in the sidebar to enter one or more values, then select **Analyze Report**.

The supported inputs are:

| Value | Unit |
|---|---|
| Hemoglobin | g/dL |
| Fasting sugar | mg/dL |
| BP systolic | mmHg |
| BP diastolic | mmHg |
| Cholesterol | mg/dL |
| Creatinine | mg/dL |
| WBC count | cells/uL |

Reference ranges are defined in `report_analyzer.py`. They are general reference values and may vary by patient, laboratory, and testing method.

### Conversations

- Select **New Conversation** to start a new thread.
- Select a conversation ID in the sidebar to reopen a saved thread.
- Conversation state is stored in `chatbot.db`.

## Running the CLI Test

From the project directory:

```powershell
python test.py
```

This sends a sample lab-report question through the LangGraph chatbot and prints the response.

## Project Structure

```text
backend.py          LangGraph agent and SQLite conversation checkpointer
frontend.py         Streamlit user interface
report_analyzer.py  Lab reference-range analysis tool
tools.py            BMI, web search, doctor, and report tools
test.py             Basic chatbot test script
requirements.txt    Python dependencies
chatbot.db          SQLite conversation database
```

## Configuration

The application reads `GEMINI_API_KEY` from the environment or a local `.env` file. Do not commit API keys or other secrets to source control.
