Dockerized Flask Application

## About
A simple Python Flask web application containerized using Docker.

## Technologies Used
- Python
- Flask
- Docker
- Docker Hub
- Git & GitHub

## Project Structure
- app.py - Flask web application
- Dockerfile - Docker build instructions
- requirements.txt - Python dependencies

## How to Run

### Pull from Docker Hub
docker pull pallavi3108/myflaskapp
docker run -p 5000:5000 pallavi3108/myflaskapp

### Or build locally
git clone https://github.com/palzn/dockerized-flask-app1.git
cd dockerized-flask-app1
docker build -t myflaskapp .
docker run -p 5000:5000 myflaskapp

## Open in Browser
http://localhost:5000

## Docker Hub
https://hub.docker.com