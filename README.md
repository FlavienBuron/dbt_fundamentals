# dbt Fundamentals

A hands-on learning repository for exploring **dbt (data build tool)** and modern analytics engineering workflows.

The project uses dbt v2, DuckDB and SQL to learn how to build, test and organize data transformation pipelines locally, without requiring a cloud data warehouse.

## Tech Stack

| Technology                        | Purpose                                      |
| --------------------------------- | -------------------------------------------- |
| [dbt](https://www.getdbt.com/) v2 | Data transformation and modelling            |
| [DuckDB](https://duckdb.org/)     | Local analytical database                    |
| [uv](https://docs.astral.sh/uv/)  | Python dependency and environment management |
| SQL / Jinja                       | Data modelling and reusable transformations  |
| Git                               | Version control                              |

## Repository Structure

```text
dbt_fundamentals/
├── dbt_project.yml
├── models/
│   └── example/
├── macros/
├── seeds/
├── snapshots/
├── tests/
├── analyses/
└── jaffle_shop/
    ├── dbt_project.yml
    ├── models/
    │   ├── staging/
    │   └── marts/
    ├── macros/
    ├── seeds/
    ├── packages.yml
    └── README.md
```

The repository currently contains two dbt projects:

- **Root project:** Initial dbt project scaffold.
- **Jaffle Shop:** A more realistic example project used to explore staging models, marts, seeds, macros and data transformations.

Jaffle Shop is the primary learning project.

## Environment Setup

The project uses `uv` to manage dependencies.

Install dependencies:

```bash
uv sync
```

Check the dbt installation:

```bash
uv run dbt --version
```

The current environment uses dbt v2 with DuckDB support.

## Database Configuration

The DuckDB connection is configured through:

```text
~/.dbt/profiles.yml
```

The local development database is:

```text
dev.duckdb
```

The profile is named `dbt_fundamentals`, with a development target named `dev`.

Validate the connection:

```bash
uv run dbt debug
```

## Running the Project

Navigate to the Jaffle Shop project:

```bash
cd jaffle_shop
```

Build models and execute tests:

```bash
uv run dbt build
```

Other useful commands:

```bash
# Execute models
uv run dbt run

# Execute tests
uv run dbt test

# Load CSV seed files
uv run dbt seed

# Generate documentation
uv run dbt docs generate
```

## Learning Objectives

The repository is intended to explore the core concepts of dbt and analytics engineering:

- **Data modelling:** Organizing transformations into staging and mart layers.
- **SQL transformations:** Building modular, reusable SQL models.
- **Testing:** Validating data quality and model assumptions.
- **Macros:** Reusing SQL logic through Jinja.
- **Dependencies:** Understanding relationships between models.
- **Seeds:** Loading static datasets into the warehouse.
- **Documentation:** Generating documentation and exploring data lineage.
- **Development workflows:** Using Git and CLI-based development.

## Future Work

Potential extensions as the learning progresses:

- Implement source definitions and freshness checks.
- Explore incremental models.
- Add custom data quality tests.
- Introduce snapshots and slowly changing dimensions.
- Configure SQL linting and formatting.
- Integrate automated dbt tests into GitHub Actions.
- Connect dbt to a cloud data warehouse such as Snowflake.

## Development Philosophy

The focus is on understanding dbt's underlying concepts and developing practical analytics engineering skills through local, reproducible projects.

The local DuckDB setup provides a lightweight development environment before moving toward cloud-based data platforms and production-oriented workflows.
