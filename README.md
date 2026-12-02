# RickyGPT
#1. Clone the repository
git clone https://github.com/entbappy/BappyGPT.git
2. Navigate to the project directory
cd BappyGPT
3. Create a virtual environment
Using conda:

conda create -n bappygpt python=3.11 -y
4. Activate the virtual environment
conda activate bappygpt
5. Install dependencies
pip install -r requirements.txt
Environment Variables
Create a .env file in the project root directory.

GOOGLE_API_KEY=your_google_api_key
GOOGLE_MODEL=gemini-2.5-flash

TAVILY_API_KEY=your_tavily_api_key

LANGSMITH_TRACING=false
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=bappygpt
If you do not want to use LangSmith tracing, keep:

LANGSMITH_TRACING=false