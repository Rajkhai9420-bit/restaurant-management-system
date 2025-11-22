# 🍽️ Restaurant Management System

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/flask-2.0+-green.svg)
![SQLite](https://img.shields.io/badge/sqlite-3-lightgrey.svg)
![License](https://img.shields.io/badge/license-MIT-orange.svg)

> A full-stack restaurant management system built with Python Flask, SQLite database, and vanilla JavaScript. Features menu management, table bookings, order processing, and customer feedback.

## ✨ Features

### For Restaurant Owners
- 📝 Menu Management - Add dishes with prices and images
- 🪑 Table Management - Track availability and status
- 💰 Income Tracking - Monitor revenue
- 📦 Order Management - View customer orders
- ⭐ Feedback System - View ratings and reviews

### For Customers
- 🏪 Browse Restaurants
- 🍕 View Menus with prices
- 🛒 Shopping Cart and orders
- 📅 Table Bookings
- 💬 Leave Feedback

## 🛠️ Tech Stack

- **Backend:** Python, Flask, SQLAlchemy
- **Database:** SQLite (connected via SQLAlchemy ORM)
- **Frontend:** HTML5, CSS3, JavaScript
- **Security:** Password hashing, SQL injection prevention

## 📦 Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)
- Modern web browser

### Quick Start

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/restaurant-management-system.git
cd restaurant-management-system

# Install dependencies
pip install -r requirements.txt

# Start the server
python app.py

# Open index.html in your browser
```

The database will be automatically created with demo data on first run.

## 🚀 Usage

### Creating Accounts

**Restaurant Owner:**
1. Click "Register" → Select "Restaurant (Owner)"
2. Enter details and login
3. Access the management dashboard

**Customer:**
1. Click "Register" → Select "User (Customer)"  
2. Enter details and login
3. Browse and order from restaurants

### Demo Data
- Pre-seeded restaurant: "Spice & Flavor"
- 3 sample menu items
- 3 sample tables

## 📚 API Endpoints

Base URL: `http://localhost:5000/api`

- `POST /api/register` - Register user/restaurant
- `POST /api/login` - User authentication
- `GET /api/restaurants` - List all restaurants
- `GET /api/restaurants/:id` - Get restaurant details
- `POST /api/restaurants/:id/menu` - Add menu item
- `POST /api/restaurants/:id/tables` - Add/update table
- `POST /api/restaurants/:id/orders` - Place order
- `POST /api/restaurants/:id/feedback` - Submit feedback
- `POST /api/restaurants/:id/income` - Add income entry

## 🗄️ Database Schema

### Tables
- **User** - User accounts (customers & owners)
- **Restaurant** - Restaurant information
- **MenuItem** - Menu items with prices
- **Table** - Restaurant tables
- **Order** - Customer orders
- **Feedback** - Customer reviews
- **Income** - Revenue tracking
- **Booking** - Table reservations

### How Database is Connected

This project uses **SQLAlchemy ORM** to connect Python code to SQLite database:

```python
# Database configuration in app.py
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///rms.db"
db = SQLAlchemy(app)

# Define table as Python class
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(150))

# Create tables automatically
db.create_all()

# Add data (no SQL needed!)
user = User(name="John")
db.session.add(user)
db.session.commit()
```

## 🔐 Security Features

- ✅ Password hashing with Werkzeug
- ✅ SQL injection prevention via SQLAlchemy ORM
- ✅ XSS protection with HTML escaping
- ✅ CORS configuration

## 🐛 Troubleshooting

**"Module not found"**  
→ Run: `pip install -r requirements.txt`

**"Port 5000 already in use"**  
→ Change port in app.py or stop conflicting application

**"Cannot connect to server"**  
→ Ensure Flask server is running: `python app.py`

**Database errors**  
→ Delete `rms.db` and restart server

## 📁 Project Structure

```
restaurant-management-system/
├── app.py              # Flask backend
├── index.html          # Frontend UI
├── requirements.txt    # Dependencies
├── README.md          # Documentation
├── .gitignore         # Git ignore rules
└── rms.db            # SQLite database (auto-generated)
```

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push and open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 👨‍💻 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Flask and SQLAlchemy documentation
- Flaticon for icons
- All contributors

## 🔮 Future Enhancements

- [ ] Payment gateway integration
- [ ] Real-time notifications
- [ ] Email notifications  
- [ ] Mobile app
- [ ] Advanced analytics
- [ ] QR code menu system

---
