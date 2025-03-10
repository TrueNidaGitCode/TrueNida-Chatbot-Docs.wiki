3.1 Prerequisites
✔ OS: Windows/Linux/Mac
✔ Python (3.8+) – AI models
✔ Node.js (v18+) – Backend
✔ Git – Version control
✔ Pinecone & LangChain Accounts – AI-powered search

3.2 Setting Up the Environment
Step 1: Clone the Repository
sh
Copy
Edit
git clone https://github.com/YOUR_USERNAME/truenida-ai-powered.git
cd truenida-ai-powered
Step 2: Set Up Virtual Environment (Python)
sh
Copy
Edit
python -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate      # Windows
Step 3: Install Dependencies
sh
Copy
Edit
pip install -r requirements.txt
npm install  # For Node.js backend
Step 4: Configure Environment Variables
Create a .env file and add:

ini
Copy
Edit
PINECONE_API_KEY=your_pinecone_key
PINECONE_ENV=your_pinecone_environment
MONGO_URI=your_mongo_db_uri
📌 See also: [[AI Integration]]

