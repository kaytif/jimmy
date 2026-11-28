# Workout Tracker

A workout tracker I built for myself using Go and PostgreSQL in the backend, React frontend. I built the frontend with the help of Codex, but Backend was all me! I also implemented dockerization, CI/CD pipelines using GitHub actions to teach myself production grade practices. I wrote unit tests, and some integration tests. 

This project was really a journey, as I had aimed to make something useful for myself but also simulate a real SWE production grade environment.

## Tech stack:
Backend: Go

Database: PostgreSQL

Frontend: React, TypeScript (frontend was built with heavy assistance from Codex)

Containerization: Docker, Docker Compose

CI/CD: GitHub Actions

Deployment: Render

## Design decisions
The philosophy of this app was to create the lowest possible friction. So I kept it really simple. I want to quickly be able to log workouts, and see when the days I have worked out in an illustrative calendar. I realized how crucial it is to come up with a clean and dependable database schema, where various relationship exists between different data categories. Do that effect, I handled dependencies and unique constraints.

I also tried to learn more about system design and implementing system design concepts for scalabale apps such as row locking, concurrrency, ACID principles, Database normalization.


## System design features and considerations
1. Relational data modelling
2. Foreign key constraints
3. Database normalization
4. Concurrency and race conditions


Here are the features I tried to implement and issues I tried to handle:
1. Allows user to register and login
2. Authentication and authorization using cookie based and token based
3. Allows creating programs with multiple exercises
4. Allows creating exercises
5. Allows creation recording of workouts with set programs
6. Shows worksouts in illustrative calendar for quick glance of workouts done



 Here is the app link: https://workout-tracker-u55z.onrender.com/ 

## API endpoints

Log in to receive the `session` cookie, then send it with requests that require authentication.

| Method | Endpoint | Session required | Description |
| --- | --- | --- | --- |
| `POST` | `/api/register` | No | Create an account. |
| `POST` | `/api/login` | No | Verify credentials and set the session cookie. |
| `GET` | `/api/workouts` | Yes | List your workouts. |
| `GET` | `/api/workouts?id={id}` | Yes | Get a workout with its exercises and sets. |
| `POST` | `/api/workouts` | Yes | Create a workout. |
| `PUT` | `/api/workouts?id={id}` | Yes | Update a workout. |
| `DELETE` | `/api/workouts?id={id}` | Yes | Soft-delete a workout. |
| `GET` | `/api/exercises` | Yes | List your exercise library. |
| `POST` | `/api/exercises` | Yes | Create an exercise. |
| `PUT` | `/api/exercises?id={id}` | Yes | Update an exercise. |
| `DELETE` | `/api/exercises?id={id}` | Yes | Delete an exercise from your library. |
| `GET` | `/api/programs` | Yes | List your programs. |
| `GET` | `/api/programs?id={id}` | Yes | Get a program with its exercises. |
| `POST` | `/api/programs` | Yes | Create a program. |
| `PUT` | `/api/programs?id={id}` | Yes | Update a program. |
| `DELETE` | `/api/programs?id={id}` | Yes | Delete a program. |
| `POST` | `/api/workout-exercises` | Yes | Add an exercise to a workout. |
| `DELETE` | `/api/workout-exercises?id={id}` | Yes | Remove an exercise and its sets from a workout using the workout-exercise ID. |
| `POST` | `/api/program-exercises` | Yes | Add an exercise to a program. |
| `DELETE` | `/api/program-exercises?id={id}` | Yes | Remove an exercise from a program using the program-exercise ID. |
| `POST` | `/api/exercise-sets` | Yes | Log a set for a workout exercise. |
| `DELETE` | `/api/exercise-sets?id={id}` | Yes | Delete a logged set. |

## Run locally

From the repository root:

```powershell
docker compose up -d --build
cd frontend
npm.cmd install
npm.cmd run dev
```

