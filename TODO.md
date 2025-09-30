# Recipe Recommender Backend Server Startup Instructions

To start the backend Flask server, follow these steps:

1. Open a terminal and navigate to the backend directory:
   ```
   cd recipe-recommender/backend
   ```

2. (Optional but recommended) Create and activate a Python virtual environment:
   - On Windows:
     ```
     python -m venv venv
     venv\\Scripts\\activate
     ```
   - On macOS/Linux:
     ```
     python3 -m venv venv
     source venv/bin/activate
     ```

3. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Run the Flask backend server:
   ```
   python app.py
   ```

The server will start on port 5000 by default.

5. Once the backend server is running, you can open the frontend app (usually on port 3000) and try fetching recipes again.

---

If you want me to run the backend server for you or help with any errors during setup, please let me know.
