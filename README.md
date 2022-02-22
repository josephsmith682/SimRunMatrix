# SimRunMatrix

A system designed for the simulation and management of demanding workloads, encompassing geometric operations and machine learning tasks. SimRunMatrix provides tools to simulate runtime environments, manage isolation using containerization principles, track hardware performance, and handle the underlying logistics of executing complex processes.

## 🚀 Features

*   **Workload Simulation:** Simulates complex geometric operations alongside Machine Learning (ML) workloads.
*   **Runtime Management:** Provides adapter classes for managing external runtime environments (e.g., Firecracker runtime integration and Docker handling).
*   **Hardware Metrics Tracking:** Collects and logs detailed hardware performance metrics related to execution context.
*   **Resource Isolation:** Implements mechanisms for isolating execution environments, including specialized tools for CAD roots and memory management.
*   **Performance Benchmarking:** Includes tools for launching and monitoring specific benchmarks (e.g., NCLT benchmark and CNN training progress).
*   **Event Routing and Persistence:** Uses an internal event bus system (`buddy_event_bus`) and mechanisms for persistent data storage.
*   **API Client & Architecture:** Designed around clear API clients and a modular architecture (`smolvm_architecture`) facilitating sophisticated operation execution.

## ✨ Getting Started

These instructions will guide you through setting up and running SimRunMatrix locally.

### Prerequisites

Ensure you have Python installed (recommended stable version >= 3.8).

### Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/josephsmith682/SimRunMatrix.git
    cd SimRunMatrix
    ```

2.  **Install Dependencies:**
    Install the required Python packages. You may need to define the dependencies explicitly in `src/dependencies.py` or using a standard `requirements.txt` if one is generated.
    ```bash
    pip install -r src/dependencies.txt # Assumes dependencies are listed in this file
    ```
    *Note: Consult `src/dependencies.py` for the definitive list of required packages.*

## ⚙️ Usage

The SimRunMatrix system interacts primarily through the modules and execution files provided within the `src/` directory.

### Benchmarking a Workload

For performance tracking, scripts like those in `src/nclt_benchmark.launch.py` and `src/benchmark_progress.py` provide launchers for defining specific scenarios. To simulate a specific environment runtime:

1.  Use functions within `src/firecracker_runtime_adapter.py` or `src/docker_handler.py` to define the external sandbox.
2.  Utilize core geometric tools in `src/geometry_operations.py` for related geometric transformations.

### Execution Environment

The system manages environment isolation and state via event messaging (`src/buddy_event_bus.py`). Custom runtime and metadata management involves:

*   **Configuration:** Review `src/simulation_config.py` for system-wide parameters.
*   **Persistence:** Manage state and run history using `src/token_persistence.py`.
*   **Data handling:** Process system metadata in `metadata.json` and historical inputs/outputs in `chat_data.json`.

## 🤝 Contributing

We welcome contributions to improve the simulation accuracy, extend the runtime adapters, and enhance the performance monitoring utilities. Please review the contribution guidelines (if provided separately).