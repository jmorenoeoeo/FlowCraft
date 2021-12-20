# FlowCraft

FlowCraft is an orchestration framework designed for building intelligent conversational agents and complex workflow processing. It provides a robust structure for managing session states, handling API middleware, implementing integrity checks, and orchestrating interconnected steps across multi-step interactions.

## ✨ Features

*   **Intelligent Agent Orchestration:** Manages the execution flow of conversational agents.
*   **Session State Management:** Monitors and manages complex session states throughout the workflow.
*   **API Middleware:** Facilitates standardized API communication and manages flow control via middleware.
*   **Integrity Checks:** Implements integrity checks to ensure the correctness and consistency of complex workflows.
*   **Service Integration:** Provides access to specific business service logic (e.g., order processing).
*   **Modularity:** Designed to be modular, connecting various components, services, UI providers, and data schemas.

## 🛠️ Setup

FlowCraft is structured around YAML configuration files for deployment and orchestration, alongside modular Python components for handling core logic.

**Prerequisites:**
Ensure you have Python configured (version noted in setup logic assumed), and necessary environment setup completed.

**Installation Steps:**

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jmorenoeoeo/FlowCraft.git
    cd FlowCraft
    ```

2.  **Environment Setup:** (Specific requirements for environment/dependencies would be defined here, assuming Python dependency installation based on the framework structure).

3.  **Configuration:** The orchestration flow is defined through the dedicated YAML files, guiding deployment and execution parameters:
    *   `calendly_api.yaml`: Configuration for specific API integrations.
    *   `deploy_docs.yaml`: Documentation and deployment directives.
    *   `nimbalyst_app.yaml`: Application-specific settings.

## 📚 Usage

FlowCraft uses a composite structure of configuration and Python service layers to orchestrate work.

**Workflow Orchestration:**
Workflows are defined by linking services (like `OrderService`) via central session managers (`session_manager.py`), API layers, and state checks (`integrity_check.py`).

**Agent Interaction:**
The framework allows for the setup and interaction with intelligent agents via `agent_client.py`.

**Data Flow:**
Database schema details (`user_group_schema.py`) are integrated into the session state management flow to ensure state coherence across API and service interactions.

## ⚙️ Core Components

The framework is built upon core functionalities encapsulated in the following modules:

*   **Session Management:** Handles the persistent management of conversation and workflow states (`src/core/session_manager.py`, `src/core/conversation_resumer.py`).
*   **Integrity Checks:** Guarantees the integrity of the data and flow during processing (`src/core/integrity_check.py`, `src/agent_checks.py`).
*   **API Handling:** Routes requests and manages middleware functionality for API interaction (`src/api/api_middleware.py`, `src/api/plugin_api.py`).
*   **Service Layer:** Provides exposed business capabilities necessary for the flows (e.g., transactional logic via `src/service/order_service.py`).
*   **UI & Utility:** Implements frontend interaction support (`src/ui/provider_ui.py`, `src/ui/gui_spin_wrapper.py`) and utility functions necessary for processing data (`src/utils/storyboard_processor.py`, `src/utils/popup_get_date.py`).

## 🧪 Testing

The robustness of the workflows is verified through an extensive set of defined tests covering conversational flows and specific feature behaviors.

*   `tests/conversation_flow_tests.py`: Validates end-to-end conversation workflows.
*   `tests/shell_session_tests.py`: Tests interactions related to shell session management.
*   Other unit tests ensure services and core flow components (`tests/blender_focus_test.py`, `test_dict.py`).