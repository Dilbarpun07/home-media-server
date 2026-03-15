# Media Server (Homelab)

This repository contains the configuration for my self-hosted media server running on an **Intel NUC with Ubuntu Server**.

The stack is built with **Docker Compose** and manages downloading, organizing, and streaming media automatically.

## Server Environment

Hardware:

* Intel NUC mini PC

Operating System:

* Ubuntu Server

Container Runtime:

* Docker
* Docker Compose

The server runs as part of my personal **homelab setup** used for learning Linux, Docker, and self-hosting services.

## Stack

Main services used in this setup:

* Jellyfin – Media streaming server
* qBittorrent – Torrent downloader
* Sonarr – TV series management
* Radarr – Movie management
* Prowlarr – Indexer manager

## Folder Structure

media-server/
├── docker-compose.yml
├── config/
├── downloads/
└── media/

* `docker-compose.yml` → Defines containers and services
* `config/` → Persistent configuration for each service
* `downloads/` → Torrent download directory (not tracked in Git)
* `media/` → Organized media library (not tracked in Git)

## Running the Server

Start all services:

docker compose up -d

Stop the server:

docker compose down

Check running containers:

docker ps

## Rebuilding the Server

git clone https://github.com/<your-username>/media-server.git
cd media-server
docker compose up -d

All services will start using the saved configuration.
