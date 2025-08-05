# 🧙‍♂️ Welcome to Progress RPG

**Progress RPG** is a mediaevalfantasy-themed productivity app designed to help people stay focused, complete tasks, and build better habits.

This project combines:
- A Django backend (Python)
- A React frontend (JavaScript)

## 🚀 Getting Started

1. **Clone the repo**
```
bash
git clone https://github.com/your-username/progress-rpg.git
cd progress-rpg
```

2. **Install dependencies**

- Backend:
```
pip install -r requirements.txt
```

- Frontend:
```
cd frontend
npm ci
```

3. **Run the app**

- Backend:
```
daphne -b 127.0.0.1 -p 8000 progress_rpg.asgi:application
```

- Frontend:
```
cd frontend
npm run dev
```

## 🧪 Running Tests
```
python manage.py test        # backend tests
npm run test                 # frontend tests (e.g. Playwright)
```

## 📦 Deployment
The app deploys automatically to Heroku when changes are pushed to staging. Then Heroku pipeline is used to promote staging to production.
See .github/workflows for CI/CD setup.

## 💬 Get Involved
- Check the [Issues](https://github.com/gaidheal1/ProgressRPG/issues)
- Join discussions
- Submit a pull request
Thanks for being here! ✨