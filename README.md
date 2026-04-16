# opal-test-tracker

Test repository used to validate Opal's GitHub tracker adapter
and Claude Code agent runtime end-to-end.

This repo contains intentionally minimal content so that issues
can be picked up and worked on by an Opal-driven agent.

## Setup

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

### Environment Variables

Copy the example env file and fill in the required values:

```bash
cp .env.example .env
```

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `SECRET_KEY` | Application secret key | Yes |
| `DEBUG` | Enable debug mode (`true`/`false`) | No (default: `false`) |

### Running with Docker Compose

```bash
docker-compose up
```

The application will be available at `http://localhost:3000`.
