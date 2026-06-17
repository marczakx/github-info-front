
GitHub info - Angular frontend
==============================

![diagram](https://github.com/marczakx/github-info-front/assets/67674240/926bd354-98a3-4861-bd61-075102699cf5)

The diagram shows this application (gitinfo-front) and the backend applications. The rectangle shows backend applications and their connection to the GitHub API. We can run applications in the rectangle using docker compose and the command:
```sh 
docker-compose up -d
```

See:

[github-info](https://github.com/marczakx/github-info) [![docker](https://img.shields.io/docker/v/marczakx/github-info?label=Docker%20image&sort=semver)](https://hub.docker.com/r/marczakx/github-info)

[auth-service](https://github.com/marczakx/auth-service) [![docker](https://img.shields.io/docker/v/marczakx/auth?label=Docker%20image&sort=semver)](https://hub.docker.com/r/marczakx/auth)

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

To run via Docker:
```sh
docker run -p 4545:4200 -it --rm -v $(pwd):/app -w /app node:22 sh -c "npm install -g @angular/cli && npm install --save-dev @angular-devkit/build-angular&& ng serve --host 0.0.0.0"
```
