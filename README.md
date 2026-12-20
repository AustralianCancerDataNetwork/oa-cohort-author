# oa-cohort-author

`oa-cohort-author` provides a Python API for managing cohort and report definitions based on the models in `oa-cohorts`. It supports workspace retrieval, validation, SQL previews and changes to stored definitions and their relationships.

The authoring service uses the configuration database and does not require a connection to the PostgreSQL CDM runtime or its omop-constructs materialized views. SQLite is supported for this configuration-only workflow. Report execution is handled separately by oa-cohorts against the PostgreSQL runtime.

```mermaid
flowchart TD
    Client["Dashboard or agent integration"]
    Author["oa-cohort-author<br/>AuthoringService"]
    ConfigDB[("Configuration database<br/>definitions and relationships")]
    Core["oa-cohorts<br/>models and SQL compiler"]
    RuntimeDB[("CDM runtime database<br/>constructs and materialized views")]

    Client -->|Python API| Author
    Author -->|reads and writes| ConfigDB
    Author -->|uses domain models and SQL compiler| Core
    Core -.->|report execution| RuntimeDB
```

The hosting application is responsible for database session management, authentication and authorisation. The same API can be used directly by an application or exposed through an agent integration.

## Installation

```bash
uv add oa-cohort-author
```

## Retrieving definitions

`AuthoringService` operates on a SQLAlchemy `Session` supplied by the caller. It does not manage its own database engine or sessions.

```python
from sqlalchemy.orm import Session

from oa_cohort_author import AuthoringService

authoring = AuthoringService()


def open_report(session: Session, short_name: str):
    return authoring.get_report_workspace_by_short_name(session, short_name)
```

A workspace contains the definition and associated authoring information required to inspect or edit it.

| Method | Returns |
|---|---|
| `list_reports` | Report listing |
| `get_report_workspace_by_short_name` | Report workspace |
| `get_dash_cohort_workspace_by_short_name` | Cohort workspace |

## Validation and editing

Use `validate_entity` to validate a proposed definition without persisting changes.

Create, update, link, unlink, clone-for-edit and delete operations return a `MutationResult` containing:

- `ok`: whether the operation succeeded.
- `validation`: validation results.
- `errors`: details of operation failures.

### Transaction management

Successful mutations commit the supplied session. Database and operation exceptions trigger a rollback. Validation failures return a `MutationResult` without persisting the proposed changes.

Use a dedicated session for mutation operations, as commits and rollbacks also affect unrelated pending changes in the supplied session.

## Compatibility

Supported `oa-cohorts` versions: `>=0.14,<0.19`.

## Development

```bash
uv sync --all-extras --dev
uv run pytest -q
uv run ruff check .
```
