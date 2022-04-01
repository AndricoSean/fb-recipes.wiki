# Setting Up Local Tunnel Locally

localtunnel exposes your localhost and is useful for external webhook testing that have callbacks.

## Install localtunnel globally

```npm install -g localtunnel```

## Usage
Run this command to use the Tunnel for the API. SUB DOMAIN should be replaced with any lowercased string of your choice, such as your first name

```lt --host https://tunnel.fbrecepies.com --port 4040 --subdomain <SUB DOMAIN>```