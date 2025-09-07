# Sharmaji ChatBot  

## 📂 Directory Structure
- **backend** → Python FastAPI backend code  
- **db** → Database dump (import into MySQL via MySQL Workbench)  
- **dialogflow_assets** → Training phrases and intents for Dialogflow  
- **frontend** → Website code  

---

## ⚙️ Installation  

Install required modules:  
```bash
pip install mysql-connector
pip install "fastapi[all]"
```

Or install everything in one go:  
```bash
pip install -r backend/requirements.txt
```

---

## 🚀 Start FastAPI Backend Server  

1. Navigate to **backend** directory  
2. Run:  
```bash
uvicorn main:app --reload
```

---

## 🌐 Ngrok for HTTPS Tunneling  

1. Download ngrok: [https://ngrok.com/download](https://ngrok.com/download)  
2. Extract and place `ngrok.exe` in a folder  
3. Open CMD in that folder and run:  
```bash
ngrok http 8000
```

⚠️ *Note: ngrok sessions can timeout. Restart if you see "session expired".*  

---

## ❤️ Final Note  
Made with love by **Shivam**
