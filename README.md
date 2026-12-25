# Purrblish docker-compose example

This repository contains a minimal example of how to use Docker Compose to set up Purrblish and Caddy in front of it.

## Usage

Please see [the official docs][docs] for full details. In theory, this should be ready-to-go, but you might have to `chown -R 10001:10001 webroot/` to make sure it's writeable by the Purrblish service.

[docs]: https://purrblish.com/host/
