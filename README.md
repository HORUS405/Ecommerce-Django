# Ecommerce-Django

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-Django-092E20?style=flat-square&logo=django&logoColor=white)
![Status](https://img.shields.io/badge/Status-Early_Learning_Project_(2021)-6B7280?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-00FF88?style=flat-square)

An early Django e-commerce storefront prototype featuring product listing, shopping cart, and checkout templates backed by Bootstrap and SQLite.

---

## Project Structure

```text
Ecommerce-Django/
├── ecommerce/            # Django project settings, URL routing, WSGI config
├── store/
│   ├── templates/store/  # Storefront, cart, checkout, and base HTML templates
│   ├── views.py          # View handlers for store, cart, and checkout routes
│   ├── urls.py           # App URL patterns
│   └── models.py         # Data models
├── static/               # CSS, Bootstrap JS, and UI assets
└── manage.py             # Django CLI entrypoint
```

---

## Local Setup

```bash
git clone https://github.com/HORUS405/Ecommerce-Django.git
cd Ecommerce-Django

python3 -m venv .venv
source .venv/bin/activate
pip install django

python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## License

This project is licensed under the [MIT License](LICENSE).
