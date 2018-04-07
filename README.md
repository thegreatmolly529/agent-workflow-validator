# agent-workflow-validator

Framework for defining, modeling, executing, and rigorously testing complex agent workflows powered by large language models and structured data pipelines.

## Overview

`agent-workflow-validator` is a comprehensive framework designed to manage the full lifecycle of complex agent workflows, ensuring predictability, reliability, and adherence to defined rules. It addresses the challenges of using Large Language Models (LLMs) within structured data pipelines by providing tools to govern task execution, monitor process states, validate outputs against complex criteria, and establish robust testing protocols.

The repository integrates infrastructure management, specialized testing modules (including LLM testing), custom data handlers, and detailed execution logic to turn abstract workflow concepts into verifiable, operational systems.

## Features

*   **Workflow Definition and Modeling:** Tools for precisely defining and modeling complex, multi-step agent processes.
*   **LLM Integration:** Modules for utilizing and testing Large Language Models via specific data fetchers and model integration layers.
*   **Structured Data Pipelines:** Mechanisms for extracting, processing, and validating structured data outputs from agent execution.
*   **Execution Lifecycle Management:** Comprehensive tracking of agent activity, event triggers, and process states.
*   **Rigorous Validation:** Dedicated modules for defining and enforcing constraints (rules), replaying test scenarios, and benchmarking outcomes to verify workflow correctness.
*   **Provider/System Integration:** Adapters for interacting with external services (e.g., AWS, custom client systems) to integrate real-world data into the workflow.
*   **Testing Framework:** Extensive unit and integration tests to ensure the correctness of both the agent logic and the data processing integrity.

## Setup

This repository is designed to be self-contained, focusing on a modular Python-based structure integrated with Terraform for infrastructure management.

### Prerequisites

*   Python 3.x
*   Terraform (for infrastructure management)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/thegreatmolly529/agent-workflow-validator.git
    cd agent-workflow-validator
    ```

2.  **Set up Environment:**
    While this repository focuses heavily on internal logic scripts and configuration files, standard practices involve setting up a virtual environment.

    ```bash
    python -m venv venv
    source venv/bin/activate
    ```

3.  **Configuration (If applicable):**
    Use the provided Terraform files to manage necessary infrastructure resources, if deploying the system in a cloud environment.

    ```bash
    # Example: Initialize Terraform setup (if infrastructure setup is used)
    # Assuming configuration depends on main.tf
    # terraform init
    ```

## Usage

The framework is used to define agent-driven data pipelines and subsequently validate their behavior and adherence to success criteria.

1.  **Workflow and Prompt Definition:** Utilize modules like `system_prompts.py` to define context for the agents and `goal_api.py` to specify target objectives.
2.  **Data Acquisition:** Implement logic in `data_fetcher.py` and integrate external handlers (e.g., `garmin_client.py`, `aws_provider.py`) to retrieve required structured data.
3.  **Agent Execution:** Process the workflow through execution systems such as `process_lifecycle.py` and managed rate limiting structures (`b26_rate_limiting.py`).
4.  **Validation and Benchmarking:** Execute validation steps defined by `rules.py` and generate performance metrics by using components like `benchmark_results.py` and detailed functional tests (`test_llm_client.py`, etc.).
5.  **Reporting:** Observe and log all events and outcomes, monitored via mechanisms integrated with configuration files (`datadog_dashboard.tf`).