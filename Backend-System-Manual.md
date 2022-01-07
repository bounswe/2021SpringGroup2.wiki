# Backend App System Manual

The backend app is dockerized and it already includes the build bundle of the frontend app. To build and run the backend app, building and running using the Dockerfile is enough. Docker and docker-compose should be already installed to use it. 

There are three steps to build and run it using the Dockerfile.

1. Go to `/backend` directory
2. Run `docker-compose build` on terminal. It builds the container.
3. Run `docker-compose up` on terminal. Now the container is up on `localhost:9000`