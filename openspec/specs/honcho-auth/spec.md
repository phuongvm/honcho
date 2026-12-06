# honcho-auth

## Purpose

Specifications for the Honcho API key generation tooling, covering authentication scopes, CLI behavior, and documentation requirements for the `generate_api_key.py` utility.

## Requirements

### Requirement: Workspace-Scoped API Key Generation
The `generate_api_key.py` script SHALL generate Workspace-Scoped API keys when invoked with a `--workspace-scoped` flag. The default behavior (without the flag) SHALL remain generating a Peer-Scoped API key.

#### Scenario: Successful generation of workspace key
- **WHEN** the user executes `generate_api_key.py --workspace-scoped <peer_id> <workspace_id>`
- **THEN** the script calls the Honcho backend `POST /v3/keys` endpoint containing the `workspace_id` but omitting the `peer_id` parameter
- **THEN** the backend issues a key that is capable of managing all peers within the specified workspace
- **THEN** the script outputs the key for the user to configure in their Hermes gateway

### Requirement: Accurate Configuration Instructions
The CLI script SHALL print instructions that explicitly state whether the generated API key is a Workspace-Scoped key or a Peer-Scoped key based on the provided flags.

#### Scenario: Script output messaging for workspace scoped key
- **WHEN** the script successfully retrieves the API key using the `--workspace-scoped` flag
- **THEN** the success message explicitly notes that this is a "Workspace-Scoped" key that provides permission for the entire `hermes_workspace`

### Requirement: Agent Documentation
A `README.md` file SHALL be created in the same directory as the script to document its usage, design, and scenarios for AI agents and human developers.

#### Scenario: Documentation readability
- **WHEN** an AI agent explores the `docker-compose/honcho/tests` directory
- **THEN** they can read `README.md` to understand how to provision Peer-Scoped versus Workspace-Scoped keys
