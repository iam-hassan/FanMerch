# FanMerch

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=black)
![Redux](https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white)
![Django](https://img.shields.io/badge/Django-REST%20Framework-092E20?logo=django&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-Payments-0C2451?logo=razorpay&logoColor=white)

FanMerch is an ecommerce platform that gives influencers a dedicated storefront to sell merchandise to their fans. Creators manage products and orders through a Django REST API; fans browse, add to cart, pay with Razorpay, and track purchases from a React + Redux front end.

## Features

- **Influencer storefront** with product listings, featured collections, and product detail pages.
- **Shopping cart** managed with Redux actions, quantity updates, and persistent state.
- **User accounts** — registration, login, JWT refresh, and profile management.
- **Favourites** and a personalised wishlist tile.
- **Order management** — checkout, order history, and tracking.
- **Razorpay payments** integrated from the Django backend with order verification.
- **Django admin** for managing products, media, accounts, and orders.
- **Responsive UI** styled with styled-components, animated with custom transitions.

## Screenshots

### Home
![FanMerch home page](./ss1.jpg)

### Product list
![Product list](./ss2.jpg)

### Product details
![Product details](./ss3.jpg)

### Cart
![Cart](./ss4.jpg)

### Payments
![Payments](./ss5.jpg)

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React (Create React App), Redux, styled-components, Axios, React Router |
| Backend | Django 3.1, Django REST Framework, SimpleJWT, django-cors-headers |
| Database | MySQL (`mysql-connector-python`) |
| Payments | Razorpay Python SDK |
| Media | Pillow |

## Getting started

### Backend (Django API)

```bash
cd server/fanmerchapi
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r req.txt
```

Create a MySQL database and configure your credentials in the Django settings (`fanmerchapi/settings.py`): `DATABASES`, `CORS_ALLOWED_ORIGINS`, and Razorpay keys (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`). Then:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API runs on `http://127.0.0.1:8000`.

### Frontend (React app)

```bash
cd my-app
npm install
npm start
```

The app runs on `http://localhost:3000`. Point its API base URL at the Django server (check the Axios calls in `src/`).

### Production build

```bash
cd my-app
npm run build
```

## Project structure

```text
FanMerch/
├── ss1.jpg … ss5.jpg         # README screenshots
├── my-app/                   # React storefront
│   └── src/
│       ├── actionCreators/   # login, logout, token, cart actions
│       ├── components/       # Navbar, item cards, cart items, favourites
│       ├── assets/
│       └── store.js          # Redux store
├── server/
│   └── fanmerchapi/
│       ├── accounts/         # Users and JWT auth
│       ├── products/         # Catalogue
│       ├── orders/           # Cart, checkout, payments
│       ├── fanmerchapi/      # Django project settings/urls
│       ├── media/            # Uploaded images
│       └── req.txt           # Python dependencies
└── resource/                 # Product imagery used during development
```

## Notes

- The project was originally presented as a semester project; the README uses relative screenshot paths so images render from any fork or rename.
- The Django server expects MySQL; you can swap the engine in `settings.py` for SQLite for a quick local trial.
- Keep Razorpay keys in environment variables rather than committing live credentials.
