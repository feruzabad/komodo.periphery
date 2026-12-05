# komodo.periphery

Komodo Periphery (remote agent), run with Docker Compose. Periphery connects out to Komodo Core over Tailscale and publishes no ports.

## Install

    git clone git@github.com:feruzabad/komodo.periphery.git ~/komodo.periphery
    cd ~/komodo.periphery
    cp env.example .env && chmod 600 .env && $EDITOR .env
    sudo docker compose up -d

Periphery joins an existing Docker network (`NETWORK_NAME`) with a fixed address (`NETWORK_IPV4_ADDRESS`), both set in `.env`. Create the network first.

If that network is `internal`, it has no route out, but Periphery must reach Core and git remotes. Add a `compose.override.yaml` (git-ignored) that also joins the project's default network:

    services:
      periphery:
        networks:
          default: {}

`.env`, `keys/` and `compose.override.yaml` are git-ignored. Remove `PERIPHERY_ONBOARDING_KEY` from `.env` once the server shows up in Komodo.

## Update

    cd ~/komodo.periphery && git pull && sudo docker compose up -d

Renovate bumps the image tag (and digest) in `compose.yaml`.
