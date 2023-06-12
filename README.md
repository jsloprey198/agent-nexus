# Agent Nexus

Agent Nexus is an architectural framework designed for coordinating adaptive AI agents, managing complex persona models, and handling sophisticated background execution environments. This project outlines the core services and routing structures necessary to build and deploy a dynamic, multi-agent system.

## 🚀 Overview

Agent Nexus serves as the central nervous system for managing AI agents, allowing for sophisticated coordination, context management via persona models, and robust execution in the background. It integrates various components to enable agents to interact coherently and execute complex tasks autonomously.

## ✨ Features

*   **Adaptive AI Agent Coordination:** Provides services for coordinating multiple AI agents to work together efficiently.
*   **Persona Model Management:** Includes services for defining, managing, and handling complex persona models for specific agents.
*   **Background Execution:** Features robust infrastructure for handling sophisticated background task execution environments.
*   **Routing and APIs:** Implements systems for structured routing (`src/route`) and API handling (`msw_handlers.ts`) for external communication.
*   **Contextual Interaction:** Offers components for displaying information, defining menu IDs, and handling custom state management.
*   **Permission and Broadcast Systems:** Includes services for handling authorization, permission requests, and broadcasting agent interactions.
*   **Service Management:** Utilizes patterns for centralized configuration, environment setup, and distributed service requirements (e.g., Kafka/Redis driven notification systems).

## 🛠️ Setup and Installation

This project relies on Docker for environment setup and a unified architecture.

### Prerequisites

Ensure you have Docker installed and running on your system.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jsloprey198/agent-nexus.git
    cd agent-nexus
    ```

2.  **Build and Run Services:**
    Use the provided Docker Compose configuration to bring up the necessary infrastructure and services:
    ```bash
    docker-compose up -d
    ```

## ⚙️ Architecture Details

The repository is divided into core logic within the `src/` directory, focusing on service handlers, model definitions, configuration, and frontend presentation components.

### Key Systems

*   **Agent & Persona Management:** Services related to defining agent states and persona models (`src/persona_model.ts`, `src/broadcast_model.ts`).
*   **Execution & Backgrounding:** Services dedicated to complex execution workflows and worker management (`src/background_agent_execution_service.ts`, `src/node-vmm.ts`).
*   **Routing Layer:** Configuration for handling requests and routing agent commands (`src/route.tsx`, `src/route_setup.ts`).
*   **Configuration and State:** Centralized configuration management and distributed notification services (`src/config.ts`, `src/notification_redis_emitter.ts`).

## 🤝 Contributing

Contributions and feedback are welcome to enhance the architecture, services, and agent coordination logic.