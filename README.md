# Sentinel-Flow

[![License](LICENSE)](LICENSE)

A powerful framework designed for securing data provisioning, delegating complex tasks to specialized agents, and actively monitoring system health through comprehensive logging and state management.

## Table of Contents

* [Features](#features)
* [Installation](#installation)
* [Core Concepts](#core-concepts)
* [Architecture Overview](#architecture-overview)
* [Usage](#usage)

## Features

* **Data Provisioning Security:** Robust mechanisms to secure data provisioning workflows.
* **Agent Delegation:** Framework for efficiently delegating specific, specialized tasks to various agents.
* **System Health Monitoring:** Real-time tracking and monitoring of system health, integrated with comprehensive logging.
* **State Management:** Comprehensive handling of system states and operational history through organized state management.
* **Secure Operations:** Integrated tools for handling secrets, keys, signing, and secure external interactions.
* **Data & DB Interoperability:** Flexible methods for handling data serialization, parsing (SQL/SQLite), and result storage.
* **Thorough Testing:** Extensive unit and integration testing covering functionality, validation, security, and multi-tenancy aspects.

## Installation

This framework is built upon core services designed for scalability and reliability.

### Prerequisites

* Go environment (version 1.18+)
* Necessary environment dependencies (external services, database access)

### Setup Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/kevnguyener918/Sentinel-Flow.git
   cd Sentinel-Flow
   ```

2. **Initialize Dependencies:**
   Review the `setup_guide.txt` for prerequisites. Typically, this involves fetching necessary modules and configuring environment variables.

   *If Sentinel-Flow interacts with specific database configurations (SQL or SQLite), ensure you configure your database connection strings according to the specifications.*

   Provide instructions detailed in `setup_guide.txt` or `documentation.txt` for linking core services and agent connections.

3. **Build the Application:**
   Compile the core services using standard tooling:
   ```bash
   go build ./cmd # Or adjust path based on actual setup
   ```

4. **Run Health Checks:**
   Execute the system monitor component after provisioning your environment.
   ```bash
   ./sentinel-flow system_monitor_cmd
   ```

## Core Concepts

Sentinel-Flow is designed around modular principles, ensuring functionality is clearly separated across core domains:

### Provisioning & Delegation
The framework manages the provisioning lifecycle by using specialized agents. The process of delegating tasks to agents relies on core service orchestration and delegation logic, focusing on secure input and state update management to ensure atomic and audited task completion.

### System Health & Monitoring
Integrated system monitoring provides holistic oversight by gathering metrics, logging operational events, and ensuring system health remains stable. This includes network health checks (e.g., HCP monitoring) and granular logging derived from system calls.

### Data and State Management
All important runtime information, configuration, and transaction states are managed through internal state tracking mechanisms (`src/core`) and persistent storage using specialized persistence modules (e.g., SQL or SQLite stores). Utilities are implemented to enforce data constraints, format data correctly (JSON, custom objects), and manage text fields safely.

## Architecture Overview

The architecture is structured into distinct layers facilitating modular development and maintainability:

1. **Core Services (`src/core`):** Contains the essential business logic, data models, provisioning steps, service definitions, and error handling frameworks. This layer ensures cohesive operation and state integrity.
2. **Network & Interaction (`src/network`):** Handles all external communications, including client interactions (e.g., CVE checks) and health monitoring protocols (e.g., HPA Health).
3. **Utilities (`src/utils`):** Provides general-purpose functions, including logging services, regex operation, string length management, explanation utilities, and data import tasks.
4. **Agents & APIs:** Contains logic for task delegation (`delegate_to_agent.go`) and the server interface which manages external communication regarding provisioning status.
5. **Testing Layer (`src/tests`):** An extensive layer dedicated to verifying the correctness, security, validation, and cross-tenant integrity of all internal functions and protocols.

## Usage

Sentinel-Flow is intended to be used to automate and secure complex, multi-agent provisioning workflows. A typical flow involves:

1. **Configuration:** Load core configuration settings and initialize database connections.
2. **Provisioning Request:** Initiate a data provisioning job for a specific resource or tenant.
3. **Task Delegation:** The core service delegates granular steps or security checks to specialized agents via the delegation layer.
4. **Monitoring:** Continuously monitor the system health throughout the process using integrated monitors and logs generated by the state management system.
5. **Auditing & Reporting:** Capture system state and audit logs to ensure complete traceability of the provisioning history (`journal_obsidian_design.go`).