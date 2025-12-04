# Data Model: SDD Framework Implementation

This document outlines the key entities and their relationships within the Spec-Driven Development (SDD) Framework, derived from the feature specification (`specs/002-sdd-framework/spec.md`).

## Entities

### Entity: Project
*   **Description**: Represents an embodied-AI project, encompassing all its specifications and artifacts.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `name`: Project name (string).
    *   `purpose`: Project purpose (string).
    *   `artifact_types`: List of supported artifact types (e.g., Chapter, Lab, Python Package) (enum/string array).
*   **Relationships**: Has many `Artifacts`, many `Specifications`.
*   **Validation**: `id` is unique.
*   **State Transitions**: N/A (Project itself doesn't have a formal lifecycle in this context, but its specs and artifacts do).

### Entity: Artifact
*   **Description**: A distinct component of a project, such as a Chapter, Lab, Python Package, Dataset, Model, Hardware BOM/CAD, or CI Reproducibility Script.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `type`: Type of artifact (e.g., "Chapter", "Lab", "Python Package") (enum/string).
    *   `project_id`: ID of the parent Project (string).
*   **Relationships**: Belongs to `Project`. Has one `Specification`.
*   **Validation**: `id` is unique within a `Project`. `project_id` must reference an existing `Project`.
*   **State Transitions**: N/A (The `Specification` associated with the Artifact has a lifecycle).

### Entity: Specification (Spec)
*   **Description**: A machine-readable and human-readable document describing an Artifact.
*   **Fields**:
    *   `id`: Unique identifier (string, typically `artifact_id`).
    *   `artifact_id`: ID of the associated Artifact (string).
    *   `title`: Title of the specification (string).
    *   `description`: One-line description (string).
    *   `purpose_success_criteria`: Purpose and success criteria (string).
    *   `inputs_outputs`: Inputs/outputs (types, shapes, units) (string/structured data).
    *   `preconditions`: Preconditions (string).
    *   `functional_requirements`: List of Functional Requirements (string array).
    *   `non_functional_requirements`: List of Non-Functional Requirements (string array).
    *   `failure_modes_mitigations`: Failure modes + mitigations (string).
    *   `validation_tests`: Validation tests (string).
    *   `deliverables`: Deliverables (string array).
    *   `status`: Lifecycle status (Draft, Review, Approved, Published) (enum).
    *   `created_date`: Date of creation (date).
    *   `last_modified_date`: Date of last modification (date).
*   **Relationships**: Belongs to `Artifact`. Contains many `Functional Requirements`, many `Non-Functional Requirements`.
*   **Validation**: `id` is unique. `artifact_id` must reference an existing `Artifact`.
*   **State Transitions**: `Draft -> Review -> Approved -> Published` (with explicit approval steps).

### Entity: Functional Requirement (FR)
*   **Description**: An atomic, numbered statement defining a specific capability or behavior of an Artifact, linked to test procedures.
*   **Fields**:
    *   `id`: Unique identifier (e.g., `FR-001`) (string).
    *   `spec_id`: ID of the parent Specification (string).
    *   `description`: The requirement text (string).
    *   `linked_tests`: List of linked test procedures/files (string array).
*   **Relationships**: Belongs to `Specification`.
*   **Validation**: `id` is unique within a `Specification`. `spec_id` must reference an existing `Specification`.
*   **State Transitions**: N/A.

### Entity: Non-Functional Requirement (NFR)
*   **Description**: A constraint on an Artifact's operation, such as performance (latency, throughput), reliability, security, or cost.
*   **Fields**:
    *   `id`: Unique identifier (e.g., `NFR-001`) (string).
    *   `spec_id`: ID of the parent Specification (string).
    *   `description`: The requirement text (string).
    *   `metric`: Measurable metric (string, e.g., "latency", "memory footprint").
    *   `target`: Target value (string, e.g., "≤1 ms", "≤200 MB").
*   **Relationships**: Belongs to `Specification`.
*   **Validation**: `id` is unique within a `Specification`. `spec_id` must reference an existing `Specification`.
*   **State Transitions**: N/A.

### Entity: Data Contract
*   **Description**: A formal definition of data structures, typically using JSON Schema for datasets or `model_card.json` for models.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `spec_id`: ID of the parent Specification (string).
    *   `type`: Type of contract (e.g., "JSON Schema", "Model Card") (enum/string).
    *   `content`: The schema/contract definition (string/JSON/YAML).
    *   `pii_rules`: PII rules (string).
    *   `consent_metadata`: Consent metadata (string).
*   **Relationships**: Belongs to `Specification`.
*   **Validation**: `id` is unique within a `Specification`. `spec_id` must reference an existing `Specification`. `content` must be valid for its `type`.
*   **State Transitions**: N/A.

### Entity: API/Interface
*   **Description**: A defined method of interaction with an Artifact, including message formats (ROS2 msg, Protobuf), HTTP endpoints (OpenAPI v3), and CLI/Python API conventions.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `spec_id`: ID of the parent Specification (string).
    *   `type`: Type of interface (e.g., "ROS2 Message", "HTTP REST", "Python API", "CLI") (enum/string).
    *   `definition`: Interface definition (string/YAML/Protobuf IDL).
    *   `versioning_strategy`: Versioning strategy (string).
*   **Relationships**: Belongs to `Specification`.
*   **Validation**: `id` is unique within a `Specification`. `spec_id` must reference an existing `Specification`.
*   **State Transitions**: N/A.

### Entity: Hardware Component
*   **Description**: A physical part of an embodied-AI system, specified by a Bill of Materials (BOM), kinematics, safety features, etc.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `spec_id`: ID of the parent Specification (string).
    *   `bom`: Bill of Materials (string/structured data).
    *   `kinematics`: Kinematics description (string).
    *   `joint_ranges`: Joint ranges (string).
    *   `torque`: Torque specifications (string).
    *   `payload`: Payload capacity (string).
    *   `power_draw`: Power draw (string).
    *   `battery`: Battery specifications (string).
    *   `e_stop_wiring`: E-stop wiring description (string).
    *   `urdf_sdf`: URDF/SDF model (string).
    *   `calibration_tolerances`: Calibration steps and tolerances (string).
    *   `safety_features`: Safety features (string array).
*   **Relationships**: Belongs to `Specification`.
*   **Validation**: `id` is unique within a `Specification`. `spec_id` must reference an existing `Specification`.
*   **State Transitions**: N/A.

### Entity: Test
*   **Description**: A procedure or file (e.g., unit test, integration test, HIL test, reproducibility test) used to validate a Functional Requirement.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `fr_id`: ID of the Functional Requirement it validates (string).
    *   `type`: Type of test (e.g., "Unit", "Integration", "HIL", "Reproducibility") (enum/string).
    *   `path_or_procedure`: Path to test file or description of procedure (string).
*   **Relationships**: Validates `Functional Requirement`.
*   **Validation**: `id` is unique. `fr_id` must reference an existing `Functional Requirement`.
*   **State Transitions**: N/A.

### Entity: Deliverable
*   **Description**: An output of a chapter/lab, such as `specs/<id>.yaml`, `code/`, `docs/`, `repro/`, `hardware/`, or `outputs/`.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `spec_id`: ID of the parent Specification (string).
    *   `type`: Type of deliverable (e.g., "Spec File", "Code", "Docs", "Runbook") (enum/string).
    *   `path_or_description`: Path or description of the deliverable (string).
*   **Relationships**: Belongs to `Specification`.
*   **Validation**: `id` is unique within a `Specification`. `spec_id` must reference an existing `Specification`.
*   **State Transitions**: N/A.

### Entity: Governance Rule
*   **Description**: A guideline or process for managing changes to the Constitution or Specifications, including approval workflows and sign-offs.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `description`: The rule description (string).
    *   `applies_to`: Target of the rule (e.g., "Constitution", "Specification", "Major Safety Changes") (enum/string array).
    *   `approval_process`: Description of approval process (string).
*   **Relationships**: N/A.
*   **Validation**: `id` is unique.
*   **State Transitions**: N/A.

### Entity: Rubric
*   **Description**: A set of criteria and scoring mechanism used to evaluate the completeness and quality of chapters/labs.
*   **Fields**:
    *   `id`: Unique identifier (string).
    *   `name`: Rubric name (string, e.g., "Chapter/Lab Scoring Rubric").
    *   `criteria`: List of scoring criteria (e.g., "Spec completeness", "Implementation fidelity") (string array).
    *   `max_score_per_criteria`: Max score for each criterion (integer array).
    *   `total_max_score`: Total maximum score (integer).
*   **Relationships**: N/A.
*   **Validation**: `id` is unique.
*   **State Transitions**: N/A.
