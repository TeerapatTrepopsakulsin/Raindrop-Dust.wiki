### Environment Setup

1. Clone the repository:
```bash
git clone https://github.com/TeerapatTrepopsakulsin/Raindrop-Dust.git
cd Raindrop-Dust
```

2. Create and configure the `.env` file from `.env.sample`
```
DB_URL = your_database_url
BASE_URL = backend_url
```

3. Creating and Activating a Virtual Environment

```bash
# Create a virtual environment named 'venv'
python -m venv venv
```
Activate the virtual environment:
> On Windows:
```bash
venv\Scripts\activate
```
> On macOS/Linux:
```bash
source venv/bin/activate
```
4. Install backend dependencies:
```bash
pip install -r requirements.txt
```

5. Start the backend server:
```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload --workers 1
```

6. Start the frontend:
```bash
streamlit run frontend/app.py
```
If the problem occur, consider this [troubleshoot](https://github.com/TeerapatTrepopsakulsin/Raindrop-Dust/discussions/22#discussioncomment-12816771)