# CityAgent Development Guide

## Frontend Getting Started and Building

The Frontend uses the [Node.js](https://nodejs.org/en/download/) with the npm package manager for its components. Please download at least node v22.22.1 and npm v10.2.5 (earlier or later versions have not been tested) before getting started.

Once Node and npm have been installed, use the following commands to setup the development environment:

Clone the repository (assuming git is already installed)
```sh
git clone https://github.com/NotNeelPatel/CityAgent
```

Navigate to the `frontend` directory
```sh
cd CityAgent/frontend
```
> [!IMPORTANT]
> You will need to set environment variables. See the [environment variables](../CityAgent-Environment-Variables#frontend) page for more information.

Install necessary packages (in the `frontend` directory)
```sh
npm install
```

If you would like to deploy the frontend, you will need to build CityAgent. This will create a `dist/` folder which has the output build contents.
```sh
npm run build
```

If you would like to run the frontend locally, then you will need to run `dev`. By default, the frontend will run at http://localhost:5173/CityAgent/
```sh
npm run dev
```

For a fully local version of CityAgent, the backend and frontend must be running, and the database and LLM APIs must be configured.

## Backend Getting Started

The backend uses [Python](https://www.python.org/downloads/) and various Python AI libraries to run. Python 3.12 is recommended. Other versions of Python are untested. Ensure Python is installed before proceeding. Alternatively, [Docker](https://www.docker.com/get-started/) can be used. See [Docker Deployment](#backend-docker-deployment)

Once Python is installed, use the following commands to setup the backend environment:

Clone the repository (assuming git is already installed)
```sh
git clone https://github.com/NotNeelPatel/CityAgent
```

Navigate to the `backend` directory
```sh
cd CityAgent/backend
```
> [!IMPORTANT]
> You will need to set environment variables. See the [environment variables](../CityAgent-Environment-Variables#backend) page for more information.

> [!IMPORTANT]
> You will need to set environment variables. See the [environment variables]() page for more information.

As with any sort of Python development, it is highly recommended that a virtual environment is set up (though not necessary)
```
python3 -m venv .venv
```

Activate the virtual environment
```
source .venv/bin/activate
```

Install necessary packages (in the `backend` directory)
```sh
pip install -r requirements.txt
```

To run the backend locally, use `uvicorn`. This will start running the backend at http://localhost:8000
```sh
python -m uvicorn src.server:app --host 0.0.0.0 --port 8000 --reload
```

You can test the backend is running by running a `curl` command
```sh
curl -X GET "http://localhost:8000/health"
```

This should return
```sh
{"status":"ok"}
```

### Backend Docker Deployment

It is recommended that CityAgent is deployed using Docker as it simplifies the entire process. Once Docker is installed, use the following commands to setup a Docker environment:

Build the backend image from the `backend` directory
```sh
docker build -t cityagent-backend -f Dockerfile .
```

To run the docker container locally, use `docker run`
```sh
docker run --rm -p 8000:8000 \
  -v "$(pwd)/backend/src:/app/src" \
  cityagent-backend
```