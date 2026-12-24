# Devcontainer — Liberty Global Gateway

This devcontainer gives you a ready-to-use environment for developing and testing
the Liberty Global Cable Gateway Home Assistant custom component.

## What's included

- **Python 3.14** (same version as CI)
- **Home Assistant** (pulled in by `pytest-homeassistant-custom-component`)
- **pytest-homeassistant-custom-component** (test harness for custom components)
- **liberty-global-gateway** (the integration's library dependency)
- VS Code extensions: Python, Pylance, debugpy, Home Assistant

## First use

1. Open the folder in VS Code.
2. When prompted, click **Reopen in Container** (or run the command
   `Dev Containers: Reopen in Container` from the Command Palette).
3. The container builds and runs `pip install -r requirements_test.txt`
   automatically via `postCreateCommand`.

## Running the tests

From a terminal inside the container:

```bash
cd /workspaces/HA-Liberty-Global-Gateway
python -m pytest -v
```

To run a single test file:

```bash
python -m pytest -v tests/test_device_tracker.py
```

## Manual testing with a running Home Assistant instance

If you want to run an actual Home Assistant instance alongside the container
(for manual integration testing), use the compose file:

```bash
cd /workspaces/HA-Liberty-Global-Gateway/.devcontainer
docker compose up -d homeassistant
```

HA will be available at `http://localhost:8123`. Its config is stored in a
named Docker volume (`ha-config`) so it persists across container restarts.

## Project layout inside the container

```
/workspaces/HA-Liberty-Global-Gateway/
├── custom_components/liberty_global_gateway/   # the integration
├── tests/                                      # pytest suite
├── requirements_test.txt                       # test dependencies
└── pytest.ini                                  # pytest configuration
```

## Notes

- The container runs as user `vscode` (UID 1000) so file ownership matches your
  host machine when using a bind mount.
- `PIP_NO_CACHE_DIR=1` is set in the image; a bind mount of
  `$HOME/.cache/pip` is configured in `devcontainer.json` to speed up reinstalls
  across container rebuilds.
