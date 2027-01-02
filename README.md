# Back-End Development - Songs API

## Project Overview
RESTful API for managing songs using Python, Flask, MongoDB, and Docker.

## Features
- Application health check
- Retrieve songs
- Create songs
- Update songs by ID
- Delete songs by ID

## Environment Setup
The course-provided setup script is available at bin/setup.sh.
It is designed to install Python 3.9, create ~/venv, install dependencies, and start PostgreSQL using Docker.
Run bash bin/setup.sh in the intended course environment.

Note: The setup script has not been verified as successfully executed in the current environment.

## Dependencies
See requirements.txt for the complete dependency list.

## API Endpoints
| Method | Endpoint | Description |
| GET | /health | Health check |
| GET | /song | Retrieve songs |
| POST | /song | Create a song |
| PUT | /song/<id> | Update a song |
| DELETE | /song/<id> | Delete a song |
