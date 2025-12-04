# Data Model for Spec-Driven Development Framework

This document outlines the key entities and their relationships within the Spec-Driven Development (SDD) framework for the Physical AI & Humanoid Robotics textbook.

## Entities

### 1. Project
-   **Description**: Represents an embodied-AI project, serving as the top-level container for all related specifications and artifacts.
-   **Attributes**:
    -   `id`: Unique identifier for the project.
    -   `name`: Human-readable name of the project.
    -   `purpose`: Core purpose of the project.
    -   `target_hardware`: Description of the primary hardware used.
    -   `artifact_types`: List of artifact types included in the project.
-   **Relationships**:
    -   Has many `Artifact`s.
    -   Governed by `Governance Rule`s.

### 2. Artifact
-   **Description**: A distinct component or deliverable of a `Project`.
-   **Types**: Chapter, Lab, Python Package, Dataset, Model, Hardware BOM/CAD, CI Reproducibility Script.
-   **Attributes**:
    -   `id`: Unique identifier for the artifact (e.g., REQ-LAB01-001).
    -   `type`: Type of artifact (e.g., "Chapter", "Lab", "Dataset").
    -   `project_id`: Reference to the parent `Project`.
-   **Relationships**:
    -   Belongs to a `Project`.
    -   Has one `Specification`.
    -   May have multiple `API/Interface`s.
    -   May have multiple `Test`s.
    -   May produce multiple `Deliverable`s.

### 3. Specification (Spec)
-   **Description**: A machine-readable and human-readable document detailing an `Artifact`.
-   **Attributes**:
    -   `artifact_id`: Reference to the associated `Artifact`.
    -   `title`: Title of the specification.
    -   `description`: One-line description.
    -   `purpose_success_criteria`: Purpose and success criteria.
    -   `inputs_outputs`: Definition of inputs/outputs (types, shapes, units).
    -   `preconditions`: Conditions that must be met before artifact use.
    -   `functional_requirements`: List of `Functional Requirement`s.
    -   `non_functional_requirements`: List of `Non-Functional Requirement`s.
    -   `failure_modes_mitigations`: Potential failure modes and their mitigations.
    -   `validation_tests`: References to `Test`s for validation.
    -   `deliverables`: References to `Deliverable`s produced.
-   **Relationships**:
    -   Belongs to an `Artifact`.
    -   Comprises `Functional Requirement`s and `Non-Functional Requirement`s.

### 4. Functional Requirement (FR)
-   **Description**: An atomic, numbered statement defining a specific capability or behavior of an `Artifact`.
-   **Attributes**:
    -   `id`: Unique identifier (e.g., FR-001).
    -   `text`: Description of the requirement.
    -   `specification_id`: Reference to the parent `Specification`.
-   **Relationships**:
    -   Belongs to a `Specification`.
    -   Linked to one or more `Test`s.

### 5. Non-Functional Requirement (NFR)
-   **Description**: A constraint on an `Artifact`'s operation or quality attribute.
-   **Attributes**:
    -   `id`: Unique identifier (e.g., NFR-001).
    -   `type`: Type of constraint (e.g., latency, throughput, size, energy).
    -   `value`: The measurable value of the constraint (e.g., "≤1 ms", "≤200 MB").
    -   `specification_id`: Reference to the parent `Specification`.
-   **Relationships**:
    -   Belongs to a `Specification`.

### 6. Data Contract
-   **Description**: A formal definition of data structures and associated rules.
-   **Types**: JSON Schema for datasets, `model_card.json` for models.
-   **Attributes**:
    -   `artifact_id`: Reference to the associated `Artifact` (e.g., a Dataset or Model).
    -   `schema_definition`: The actual schema (e.g., JSON Schema content).
    -   `pii_rules`: Rules regarding Personally Identifiable Information.
    -   `consent_metadata`: Information about data consent.
-   **Relationships**:
    -   Associated with `Artifact`s (Datasets, Models).

### 7. API/Interface
-   **Description**: A defined method of interaction with an `Artifact`.
-   **Types**: ROS2 msg, Protobuf, HTTP (OpenAPI v3), CLI, Python API.
-   **Attributes**:
    -   `artifact_id`: Reference to the associated `Artifact`.
    -   `type`: Type of interface (e.g., "ROS2 msg", "HTTP API").
    -   `definition`: The interface definition (e.g., `.proto` file content, OpenAPI YAML).
    -   `conventions`: Specific conventions (e.g., Python type hints, docstrings).
-   **Relationships**:
    -   Associated with `Artifact`s.

### 8. Hardware Component
-   **Description**: A physical part of an embodied-AI system.
-   **Attributes**:
    -   `artifact_id`: Reference to the associated `Artifact` (e.g., Hardware BOM/CAD).
    -   `name`: Name of the component.
    -   `bom`: Bill of Materials.
    -   `kinematics`: Kinematic properties.
    -   `safety_features`: Description of safety mechanisms.
    -   `calibration_data`: Calibration steps and tolerances.
-   **Relationships**:
    -   Associated with `Artifact`s (Hardware BOM/CAD).

### 9. Test
-   **Description**: A procedure or file used to validate a `Functional Requirement`.
-   **Types**: Unit test, Integration test, HIL test, Reproducibility test.
-   **Attributes**:
    -   `id`: Unique identifier (e.g., `test_joint_velocity_accuracy.py`).
    -   `type`: Type of test.
    -   `description`: Description of the test.
    -   `functional_requirement_id`: Reference to the `Functional Requirement` being validated.
-   **Relationships**:
    -   Validates one or more `Functional Requirement`s.

### 10. Deliverable
-   **Description**: An output artifact of a chapter/lab.
-   **Attributes**:
    -   `id`: Unique identifier.
    -   `artifact_id`: Reference to the associated `Artifact`.
    -   `type`: Type of deliverable (e.g., `specs/<id>.yaml`, `code/`, `docs/`, `repro/`, `hardware/`, `outputs/`).
    -   `location`: File path or URI where the deliverable is located.
-   **Relationships**:
    -   Produced by `Artifact`s.

### 11. Governance Rule
-   **Description**: A guideline or process for managing changes to the Constitution or Specifications.
-   **Attributes**:
    -   `id`: Unique identifier (e.g., GR-001).
    -   `description`: Description of the rule.
    -   `scope`: Scope of the rule (e.g., "Constitution", "Specification").
    -   `approval_workflow`: Required approval workflow (e.g., 2 maintainers + safety officer).
-   **Relationships**:
    -   Applies to `Project`s and `Specification`s.

### 12. Rubric
-   **Description**: A set of criteria and scoring mechanism for evaluating chapters/labs.
-   **Attributes**:
    -   `id`: Unique identifier (e.g., RUB-001).
    -   `criteria`: List of evaluation criteria (e.g., Spec completeness, Implementation fidelity, Safety, Reproducibility).
    -   `scoring_mechanism`: Details of how each criterion is scored.
    -   `total_score`: Maximum possible score.
-   **Relationships**:
    -   Used to evaluate `Artifact`s (Chapters, Labs).