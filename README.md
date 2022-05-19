# FrameVerify

A sophisticated system for real-time 3D visualization and spatial data, integrated with comprehensive iterative testing, cryptographic validation, and dynamic configuration management. FrameVerify serves as a hub for complex data processing, geometric rendering, and secure operational control.

## ✨ Features

*   **Real-time 3D Visualization:** Core capabilities include rendering dynamic point clouds (`webgl_point_cloud_previewer.js`), visualizing Hex Grids (`hex_grid.js`), and generating Heads-Up Displays (`nebula_hud.js`) for complex spatial and geometric data.
*   **Cryptographic Validation:** Integrated mechanisms (`chain_verifier.js`, `crypto_test.js`) ensure data integrity and secure operation through cryptographic validation processes.
*   **Iterative Testing Engine:** Includes an extensive suite of dedicated tests covering optimization (e.g., `iteration_test.js`), integration, asynchronous behavior, and functional contract verification.
*   **Dynamic Configuration:** Runtime management of system parameters and rules via dynamic TOML manifest files (`rules_manifest.toml`, `module_config.toml`).
*   **Operational Control & CLI:** Provides command-line interaction (`cli.js`) and onboard script capabilities (`onboard_script.mjs`) for controlling system operations and managing state persistence.
*   **API and Service Setup:** Defined structure for server operation and handling configuration details via `src/api/server_setup.js`.
*   **Data Processing Utilities:** Specialized utilities for handling complex inputs, including Unicode escaping and citation processing (`src/utils`).

## 🚀 Setup

### Prerequisites

*   Node.js (or equivalent environment manager)
*   npm or yarn

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/thedungeater129/FrameVerify.git
    cd FrameVerify
    ```

2.  **Install Dependencies:**
    The project utilizes standard npm workflows for packaging:
    ```bash
    npm install
    # or if using a dedicated environment setup defined in pyproject.toml:
    # pip install -r requirements.txt # if Python-related dependencies exist
    ```

3.  **Development Configuration:**
    Configure your environment based on the framework directives (`vite_config.js`) and data definitions (`rules_manifest.toml`, `module_config.toml`) located in the root.

## 🛠 Usage

The system is designed around managing configuration, processing data streams, executing verifiable tests, and driving real-time visualizations.

### 1. Configuration Management

Control the system's behavior and module interactions through dynamic configuration files:
*   **`rules_manifest.toml`**: Defines core processing rules.
*   **`module_config.toml`**: Configures dynamic module parameters.

### 2. Visualization & Data Processing

Interact with the core visualization systems and data processing utilities accessible within the `src/` directory:
*   Launch the CLI to initiate operations: `node src/cli.js`
*   View live 3D data outputs (Vue components): Accessed via the application entry points to monitor real-time spatial updates.
*   Utilize core utilities, such as the `mcp_config_utils.js` and `jtd.js` modules, for handling resource and system metadata.

### 3. Iterative Testing and Validation

Integrity and robustness are enforced via comprehensive testing layers. To execute predefined validation routines:

*   **Run Specific Test Suites:** Execute module and integration checks, such as validation sequences:
    ```bash
    node tests/kdbx_uuid_test.js
    node tests/iteration_test.js
    ```

*   **Execute Full Regression Check:** Run complete node integration checks for environmental validation:
    ```bash
    node tests/node_integration_tests.js
    ```

The testing infrastructure includes suite coverage for asynchronous operations, system configuration dependencies, and data transformation/diff scenarios.