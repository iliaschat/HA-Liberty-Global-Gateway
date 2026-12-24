# Liberty Global Gateway devcontainer
# Matches the CI python version (3.14) and installs Home Assistant + test deps.
FROM python:3.14-slim-bookworm

# Avoid prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1

# System dependencies needed to build some Python packages (e.g. cryptography, aiohttp)
# and to run Home Assistant / pytest-homeassistant-custom-component
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    git \
    libffi-dev \
    libssl-dev \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user (vscode) matching devcontainer conventions
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && apt-get update && apt-get install -y --no-install-recommends sudo \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && rm -rf /var/lib/apt/lists/*

# Switch to the non-root user for pip installs (cache dir owned by vscode)
USER $USERNAME

# Upgrade pip and install test dependencies
#   - pytest-homeassistant-custom-component pins the matching Home Assistant release
#   - liberty-global-gateway is the integration's library dependency
RUN pip install --upgrade pip setuptools wheel \
    && pip install --user pytest-homeassistant-custom-component==0.13.375 liberty-global-gateway==2.0.1

# Ensure user scripts are on PATH
ENV PATH="/home/${USERNAME}/.local/bin:${PATH}"

# Set the working directory
WORKDIR /workspaces/HA-Liberty-Global-Gateway

# Switch back to root for any final setup, then back to vscode
USER root
RUN chown -R $USERNAME:$USERNAME /workspaces/HA-Liberty-Global-Gateway
USER $USERNAME

# Default command keeps the container alive
CMD ["sleep", "infinity"]
