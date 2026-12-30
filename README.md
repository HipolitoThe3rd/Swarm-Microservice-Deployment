SWARM MICROSERVICE DEPLOYMENT: SCALABLE VOTING APPLICATION

================================================================================
1. PROJECT OVERVIEW
================================================================================
This repository contains the Docker Swarm configuration for deploying a scalable, fault-tolerant, multi-service voting application ("Cats vs Dogs") along with real-time cluster monitoring via Docker Visualizer.

Key Capabilities:
- Multi-service orchestration using Docker Swarm and Docker Compose (v3.8)
- Isolated frontend and backend overlay networks for secure inter-service communication
- Persistent database storage using Docker named volumes
- Real-time container and node monitoring via Docker Visualizer
- Load-balanced voting replicas with automatic failure recovery

================================================================================
2. ARCHITECTURE & MICROSERVICES
================================================================================
The application stack consists of six independent microservices:

1. vote (dockersamples/examplevotingapp_vote:before)
   - Role: Web frontend allowing users to cast or change votes.
   - Network: frontend
   - Port: 5004:80
   - Replicas: 2 (load-balanced across Swarm)

2. redis (redis:alpine)
   - Role: In-memory message queue collecting incoming votes.
   - Network: frontend
   - Replicas: 1

3. worker (dockersamples/examplevotingapp_worker)
   - Role: Background processor reading votes from Redis and writing them to PostgreSQL.
   - Networks: frontend, backend
   - Replicas: 1

4. db (postgres:15-alpine)
   - Role: Relational database storing persistent vote tallies.
   - Network: backend
   - Storage: db-data volume (/var/lib/postgresql/data)
   - Placement Constraint: node.role == manager

5. result (dockersamples/examplevotingapp_result:before)
   - Role: Web frontend displaying live voting percentages in real time.
   - Network: backend
   - Port: 5003:80
   - Replicas: 1

6. visualizer (dockersamples/visualizer:stable)
   - Role: Real-time web dashboard showing container placement and health across Swarm nodes.
   - Port: 8080:8080
   - Volume: /var/run/docker.sock:/var/run/docker.sock
   - Placement Constraint: node.role == manager

================================================================================
3. PREREQUISITES
================================================================================
- Docker Engine / Docker Desktop (WSL 2 backend recommended on Windows)
- Terminal access (PowerShell, Command Prompt, or Bash)

================================================================================
4. DEPLOYMENT STEPS
================================================================================

STEP 1: INITIALIZE DOCKER SWARM
Initialize the manager node and verify cluster status:

    docker swarm init
    docker node ls

STEP 2: CREATE OVERLAY NETWORKS & PERSISTENT STORAGE
Create isolated overlay networks for frontend/backend traffic and a named volume for database persistence:

    docker network create --driver overlay frontend
    docker network create --driver overlay backend
    docker volume create db-data

Verify resources:

    docker network ls
    docker volume ls

STEP 3: DEPLOY THE STACK
Navigate to the directory containing docker-compose.yml and deploy the stack:

    docker stack deploy -c docker-compose.yml vote_app

STEP 4: VERIFY SERVICES
Confirm all service replicas are running:

    docker stack services vote_app

================================================================================
5. ACCESSING THE APPLICATION
================================================================================
Once all replicas reach 1/1 (and 2/2 for vote), access the interfaces in a browser:

- Voting Page:       http://localhost:5004
- Results Page:      http://localhost:5003
- Docker Visualizer: http://localhost:8080

================================================================================
6. SCALING & CLEANUP COMMANDS
================================================================================
Scale the voting frontend dynamically:

    docker service scale vote_app_vote=4

Remove the stack and clean up resources when finished:

    docker stack rm vote_app
    docker network rm frontend backend
    docker volume rm db-data
