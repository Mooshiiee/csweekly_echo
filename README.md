# CSWeekly 🖥️

A website for hosting weekly coding problems for SCSU Computer Science Club.

## 🚀 Features

- Weekly updated coding problems
- Clean, responsive UI powered by TailwindCSS and HyperUI
- Beautifully simple and lightweight Go backend using the Echo framework
- Cloud-based SQLite database with Turso
- Deployed on Digital Ocean App Engine
- Post submission form protected by a secret password configured through an environment variable

## 💻 Tech Stack

- **Backend:** Go with Echo framework
- **Database:** Turso (Cloud SQLite)
- **Frontend:** TailwindCSS, HyperUI
- **Deployment:** Digital Ocean App Engine with Heroku/Go buildpack

## 📁 Project Structure

```
csweekly/
├── db/
│   └── db.go          # Database connection initialization
├── public/            # Static files directory
├── handlers.go        # DB-connected handler functions
└── main.go           # Server initialization and routing
```

## 🔧 Configuration

The following environment variables are required:

```
DATABASE_URL=your_turso_connection_string
PORT=8080
SECRETKEY = verysecret  # used for protecting the input form
```

The application is configured to deploy on Digital Ocean App Engine using the Heroku/Go buildpack. Follow these steps to deploy:


## 📝 License or whatever

Anyone can use, modify, and publish this website. Pull requests are welcome :)

## 🙏 Acknowledgements

- [Echo Framework](https://echo.labstack.com/)
- [TailwindCSS](https://tailwindcss.com/)
- [HyperUI](https://hyperui.dev/)
- [Turso](https://turso.tech/)
- SCSU Computer Science Club
