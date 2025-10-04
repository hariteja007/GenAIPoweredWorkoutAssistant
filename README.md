# GenAI-based Gym/Workout Assistant

## ⚡ Project Overview

This is a comprehensive, cross-platform smart fitness assistant built using the **Flutter framework** and a **Python backend**, leveraging **Generative AI** and **Computer Vision** to provide highly personalized health and fitness guidance. The application is designed to enhance user safety and efficiency by tailoring fitness plans and correcting exercise form in real-time.

---

## ✨ Key Features

* **Personalized Plan Generation:** Utilizes **Generative AI** (GenAI) models to create and deliver hyper-personalized workout and diet plans tailored to user inputs.
* **Real-Time Form Correction:** Implements **Computer Vision** techniques to analyze user exercise form and provide instant feedback, **enhancing training safety and maximizing efficiency**.
* **Conversational Interface:** Built-in module for real-time fitness Q&A and continuous user support.
* **Progress Tracking Dashboard:** A dynamic dashboard developed to monitor user goals, log workout metrics, and track overall achievements.
* **Cross-Platform Application:** Developed with Flutter, targeting seamless deployment across mobile and web platforms.

---

## 🛠️ Technologies Used

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Mobile/Front-End** | **Flutter (Dart)** | Cross-platform UI development for Android, iOS, and Web. |
| **Back-End** | **Python** | Primary language for API development and AI/ML orchestration. |
| **Web Framework** | **Flask / FastAPI** | Used for building scalable and efficient API endpoints. |
| **Database** | **MongoDB / SQL** | Data persistence layer for storing user data and fitness plans. |
| **AI/ML Core** | **TensorFlow, PyTorch, GenAI, CV** | Core libraries for model building, training, and deployment. |

---

## 🚀 Setup and Installation

Follow these steps to set up and run the project locally.

### 1. Backend Setup (Python)

1. **Navigate to the Backend Directory:**
   ```bash
   cd backend/
   ```

2. **Create a Virtual Environment (Recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies:**
   
   *Ensure you have a `requirements.txt` file listing all necessary Python packages.*
   ```bash
   pip install -r requirements.txt
   ```

4. **Secure Environment Variables (Crucial Step):**
   
   * Create a file named **`.env`** in the `backend/` folder.
   * Add your database connection string and API keys to this file.
   
   **Example `.env` file:**
   ```env
   MONGO_URI="your_mongodb_connection_string"
   NGROK_AUTH_TOKEN="your_ngrok_auth_token"
   HUGGING_FACE_TOKEN="your_hugging_face_token"
   SECRET_KEY="your_secret_key"
   FLASK_ENV=development
   ```

5. **Start the Server:**
   
   *Use the command appropriate for your specific Python framework.*
   ```bash
   python app.py 
   # (or: flask run or uvicorn main:app --reload)
   ```
   
   The API should now be running (typically on `http://127.0.0.1:5000`).

### 2. Front-End Setup (Flutter/Dart)

1. **Navigate back to the Project Root:**
   ```bash
   cd ..
   ```

2. **Install Flutter Dependencies:**
   ```bash
   flutter pub get
   ```

3. **Configure Backend URL:**
   
   * Update the API endpoint URL in your Flutter configuration file to point to your running Python backend server (e.g., `http://127.0.0.1:5000`).

4. **Run the Application:**
   ```bash
   flutter run
   ```
   
   Ensure you have an active device or emulator connected.

---

