# 🍔 Takeout Express

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

A full-stack **food delivery web app** built with Django. Users can sign up, log in, browse the menu, add items to a cart, place orders and see the **calories** of each dish.

## ✨ Features

- 🔐 User registration and login [add: OTP verification, if implemented]
- 🍽️ Browse restaurant menu
- 🛒 Add to cart and place orders
- 🔥 Calorie information for every food item
- 🛠️ Django admin panel for managing menu and orders

## 🖼️ Screenshots

| Home | Menu | Cart |
|---|---|---|
| ![Home](output/home.png) | ![Menu](output/menu.png) | ![Cart](output/cart.png) |

*(Add screenshots to a `screenshots/` folder.)*

## 🧠 Tech Stack

Python · Django · HTML · CSS · [add: SQLite/MySQL]

## 📋 Requirements

- Python 3.7+
- Django 3.0+

## 🚀 Setup

**1. Clone the repository**

```bash
git clone https://github.com/mehtadigisha/Takeout-Express.git
cd Takeout-Express
```

**2. Create and activate a virtual environment** (recommended)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Set up the database**

```bash
python manage.py makemigrations
python manage.py migrate
```

**5. Create an admin user**

```bash
python manage.py createsuperuser
```

**6. Run the development server**

```bash
python manage.py runserver
```

**7. Open the app** at http://localhost:8000

## 🛣️ Future Improvements

- [ ] Online payments (Stripe test mode)
- [ ] REST API with Django REST Framework
- [ ] Order tracking and order history
- [ ] Automated tests
- [ ] Deploy live (Render / Railway)

## 👩‍💻 Author

**Digisha Mehta** · [GitHub](https://github.com/mehtadigisha) · [LinkedIn](https://www.linkedin.com/in/digishamehta10102003/)
