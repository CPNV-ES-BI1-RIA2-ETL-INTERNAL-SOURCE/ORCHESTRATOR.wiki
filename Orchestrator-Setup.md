# Orchestrator Setup

This document outlines the steps to set up and run the Orchestrator along with its associated microservices using Docker Compose.
## Prerequisites

1. Clone the following repositories:
   - [DATA-GENERATOR](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/DATA-GENERATOR-ETL)
   - [INTERNAL-SOURCE-EXTRACT](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-EXTRACT)
   - [ORCHESTRATOR](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/ORCHESTRATOR)

2. Download and extract the following tar files from their respective GitHub Actions:
   - [LOAD & DATABASE](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-LOAD/actions)
   - [TRANSFORM](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-TRANSFORM/actions)

## Docker Compose Configuration

The following `docker-compose.yml` defines the services and their configurations:

```yaml
services:
  orchestrator:
    build:
      context: ./ORCHESTRATOR
      dockerfile: Dockerfile
    container_name: "orchestrator"
    ports:
      - "8000:8000"
    networks:
      - etl

  data-generator:
    build:
      context: ./DATA-GENERATOR-ETL
      dockerfile: Dockerfile
    container_name: "data-generator"
    ports:
      - "8001:8088"
    environment:
      AWS_ACCESS_KEY_ID: AWS_ACCESS_KEY_ID
      AWS_SECRET_ACCESS_KEY: AWS_SECRET_ACCESS_KEY
    networks:
      - etl

  extract:
    build:
      context: ./INTERNAL-SOURCE-EXTRACT
      dockerfile: Dockerfile
    container_name: "extract"
    ports:
      - "8002:8000"
    networks:
      - etl

  transform:
    image: internal-source-transform:latest
    container_name: "transform"
    ports:
      - "8003:8080"
    networks:
      - etl

  load:
    image: internal-source-load:latest
    container_name: "load"
    ports:
      - "8004:8080"
    environment:
      ConnectionStrings: Server=database;Database=TrainSchedule;User=root;Password=root
    depends_on:
      - database
    networks:
      - etl
      - database

  database:
    build:
      context: ./DATABASE
      dockerfile: Dockerfile
      args:
        DB_PASSWORD: root
    container_name: "database"
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - database

networks:
  etl:
  database:

volumes:
  db-data:
```

## Commands

### Load Docker Images

Load the required Docker images from the tar files:

```bash
# Load the LOAD service
docker load -i internal-source-load.tar

# Load the TRANSFORM service
docker load -i internal-source-transform.tar

# Load the DATABASE service
docker load -i database.tar
```

### Manage Docker Containers

- **Bring down all Docker containers:**

  ```bash
  docker compose down
  ```

- **Bring up all Docker containers:**

  ```bash
  docker compose up -d --build
  ```
# ETL sequence diagram
![](https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/ORCHESTRATOR/blob/develop/diagrams/orchestrator.png)
