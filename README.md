AI-Powered Cloud Cost Optimizer (LLM-Driven)
====================================================

----------------------------------------------------
REQUIREMENTS
----------------------------------------------------
- Python 3.8 or above
- Hugging Face account
- Hugging Face API Token (Inference API access)
- Internet connection


----------------------------------------------------
SETUP INSTRUCTIONS
----------------------------------------------------

1. Clone the repository
   --------------------
   git clone https://github.com/DK-69/Cost_Optimizer_Project.git
   
   cd Cost_Optimizer_Project


2. Create virtual environment (optional)
   ------------------------------------------------------
   python -m venv venv


   Activate:
   - Windows:
     venv\Scripts\activate
   - Linux / macOS:
     source venv/bin/activate

3. Install dependencies
   --------------------
   pip install openai python-dotenv

4. Hugging Face API Token

   This project uses Hugging Face Inference API.
   Steps:
   1. Create a Hugging Face account
   2. Generate a token from:
      https://huggingface.co/settings/tokens

   HF_TOKEN=your_token

5. Create a .env file
   ------------------
   Create a file named `.env` in the project root and add:

   HF_TOKEN=your_huggingface_api_token_here

   NOTE:
   - Do NOT wrap the token in quotes


----------------------------------------------------
HOW THIS PROJECT USES LLM
----------------------------------------------------
- Uses Hugging Face Router API
- Model: meta-llama/Meta-Llama-3-8B-Instruct
- No local model download required
- Works on low-RAM systems (8GB RAM is enough)


----------------------------------------------------
RUN INSTRUCTIONS
----------------------------------------------------

Run the program:
----------------
python main.py

You will see an interactive menu:

1. Enter new project description
2. Run Complete Cost Analysis
3. View Recommendations
4. Export report
5. Exit


----------------------------------------------------
USAGE FLOW (IMPORTANT)
----------------------------------------------------

STEP 1:
-------
Choose option 1 and enter your project description.
Example:
"A cloud-based e-commerce platform using microservices,
containerized backend, and managed databases."

This generates:
- project_description.txt
- project_description.json

STEP 2:
-------
Choose option 2 to generate:
- mock cloud bills
- cost analysis
- optimization recommendations

Generated files:
- mock_billing.json
- cost_optimization.json

STEP 3:
-------
Choose option 3 to view only recommendations in CLI

STEP 4:
-------
Choose option 4 to export full cost optimization report


----------------------------------------------------
OUTPUT FILES EXPLANATION
----------------------------------------------------

project_description.json
- Structured project profile extracted by LLM

mock_billing.json
- Synthetic monthly cloud billing records

cost_optimization.json
- Total cost
- Cost per service
- Budget variance
- Multi-cloud optimization recommendations


----------------------------------------------------
ERROR HANDLING
----------------------------------------------------
- If LLM fails to generate valid JSON, the program exits safely
- Invalid project descriptions are rejected
- Strict JSON validation is enforced

----------------------------------------------------
Tools Used
----------------------------------------------------
Chatgpt(AI tool) -  for writing README and docstrings.
GeekforGeeks(Online resourse) - for concept references

