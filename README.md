# Project README

## Setup
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Run
1. Start the FastAPI app:
   ```bash
   uvicorn app.main:app --reload
   ```

## Test
1. Run the pytest unit tests:
   ```bash
   pytest -q
   ```

## Health Endpoint
- **Endpoint**: `/health`
- **Method**: `GET`
- **Response**: `{"status": "ok"}`