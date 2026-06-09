# Backend Lab

A personal backend infrastructure playground for learning, development, and experimentation.

## Purpose

This repository contains Docker Compose configurations and supporting files for running commonly used backend services locally.

The goal is to provide a reusable development environment that can be shared across multiple projects without repeatedly installing and configuring services.

## Services

* MySQL
* MongoDB
* Redis
* Kafka
* Kafka UI

Additional services may be added in the future:

* Prometheus
* Grafana
* Elasticsearch
* MinIO

## Usage

Start all services:

```bash
docker compose up -d
```

Stop all services:

```bash
docker compose down
```

View running containers:

```bash
docker ps
```

## Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Update credentials and service configuration as needed.

## Goals

* Backend engineering practice
* Spring Boot development
* System design experimentation
* Local infrastructure management
* Containerization and Docker Compose learning
