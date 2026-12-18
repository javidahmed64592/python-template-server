# Python Template Server

The FastAPI base that pi-dashboard, python-steganographer, pi-mcp-server and cyber-query-ai are built on, and a GitHub template for new ones.
Apps install it from this repository's `main` branch, so **a merge here reaches every app the next time its lock file is updated.** Treat changes to public names, configuration fields and middleware as breaking changes.

## Layout

- `python_template_server/template_server.py` - `TemplateServer`, the base class
- `python_template_server/routers/` - `BaseRouter`, and `TemplateServerRouter` with `/health`, `/config` and `/auth_enabled`
- `python_template_server/middleware/` - Request logging, nginx redirect, security headers and root path
- `python_template_server/db/` - `BaseDatabaseManager`, for SQLite through SQLModel
- `python_template_server/models.py` - Configuration and response models
- `python_template_server/main.py` - `ExampleServer`, the smallest working app

## Building an App On It

- Subclass `TemplateServer` and implement the `routers` property and `validate_config()`. Pass `package_name`, which must be the installed package's name.
- Routers subclass `BaseRouter` and add endpoints in `setup_routes()` with `add_route()`.
- Override `lifespan` for background tasks. It's a static method here, but an instance method works too.
- `super().__init__()` creates the routes, so anything that `routers` needs has to exist before that call.

## Rules That Are Easy to Break

- **There is no login here.** nginx handles it through rocket-auth-server. `/auth_enabled` only reports whether `NGINX_PROXY_URL` is set, which the sites use to show a log out button. The container publishes no ports and joins the external `authnet` network: anyone who can reach the port directly has full access, so never publish it beyond `127.0.0.1`.
- **Middleware runs in reverse order of being added,** so the last one added runs first. `RootPathMiddleware` has to stay last in `__init__`.
- **The root path is `/api` on every request.** Routes added through a `BaseRouter` use `RootPathRoute`, so `/tools` only answers on `/api/tools` and a page can have the same name. Routes added directly to `self.app`, such as pi-mcp-server's `/mcp`, answer both with and without `/api`, so don't rely on the request path for access checks.
- **Static files are mounted at `/` after the routers,** and only if `static/index.html` exists. They hide any route added later.
- **`load_config()` writes the checked configuration back** to `config.json`, so new fields appear there with their defaults.
- **Rate limits only cover routes added with `limited=True`.** Static files and routes added directly aren't limited.
- **`NginxProxyRedirectMiddleware` trusts any `X-Forwarded-Proto` header.** It sends people to the right address, but isn't access control.

## Commands

```sh
uv sync --all-extras             # Install dependencies
uv run python-template-server    # Start the example server on http://localhost:8000/api
uv run -m pytest                 # Run tests with coverage (minimum 80%)
uv run -m ty check .             # Type checking
uv run -m ruff check .           # Linting
uv run -m ruff format .          # Formatting

# Docker, without needing nginx or the authnet network
export COMPOSE_FILE=docker-compose.yml:docker-compose.dev.yml  # Publishes on 127.0.0.1 only
docker compose up --build -d
docker compose down
```

## Conventions

- Docstrings on everything, with `:param type name:` fields. Type hints everywhere.
- The version must match in `pyproject.toml` and `uv.lock`.
- CI uses the shared actions in [actions-template-python](https://github.com/javidahmed64592/actions-template-python).
