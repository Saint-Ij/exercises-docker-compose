## Containerizing the Card Validation API (Development)

Containerized the card validation API to run in a local development environment using Docker and Docker Compose.

### Setup Steps
1. **Created the `Dockerfile`**
   * Used `node` as the base image.
   * Copied the package files into the container, exposed the application port, and installed dependencies.
2. **Created the `docker-compose.yml` file**
   * Configured it to build the Docker image and set up the required environment variables.
   * Used the `command` argument to run the application in development mode.
3. **Configured Volumes**
   * Added a bind mount for all project files to allow live code modifications from the host machine.
   * Created a named volume for `node_modules` to isolate container dependencies.
4. **Started the Container**
   * Launched the development environment by running:
     ```bash
     docker compose up
     ```
