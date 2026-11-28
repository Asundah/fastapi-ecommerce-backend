# 🛒 TechHub E-Commerce API (Backend)

A robust, production-ready REST API for an e-commerce platform, built with **FastAPI**, **SQLAlchemy**, and **PostgreSQL**. Features a full shopping cart system and **M-Pesa STK Push** payment integration.

**🔴 Live API Docs:** [https://techhub-backend.onrender.com/docs](https://techhub-backend.onrender.com/docs) *(Update with your Render URL)*

## ✨ Features
- 🗄️ **PostgreSQL Database:** Hosted on Neon for reliable data persistence.
- 🛍️ **Product Management:** Seed and serve products with images.
- 🛒 **Cart System:** Add, remove, and track cart items.
- 📱 **M-Pesa Integration:** Real-time STK Push for checkout.
- 🧪 **Tested:** Includes `pytest` test suite (if you added it).
- 🐳 **Dockerized:** Ready for container deployment.

## 🛠️ Tech Stack
- **Framework:** FastAPI
- **Database:** PostgreSQL (Neon), SQLAlchemy
- **Payment:** Safaricom M-Pesa Daraja API
- **Deployment:** Render

## 🚀 Local Setup

1. Clone the repository:
   git clone https://github.com/asundah/techhub-backend.git
   cd app

2. Set up virtual environment:
python -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

3. Install dependencies:
pip install -r requirements.txt

4. Environment Variables:
Copy .env.example to .env and fill in your M-Pesa and Neon database credentials.

5. Run the server:
uvicorn app.main:app --reload
API Docs will be available at http://localhost:8000/docs.

📡 API Endpoints
GET /api/products - Fetch all products

POST /api/cart/add - Add item to cart

GET /api/cart - View cart

DELETE /api/cart/{id} - Remove from cart

POST /api/checkout - Initiate M-Pesa STK Push

POST /api/callback - M-Pesa callback handler

👨‍💻 Author
Amos Asunda
GitHub: @asundah