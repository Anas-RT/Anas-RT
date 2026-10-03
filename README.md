# Anas Kadosi

First-Class BEng (Hons) Software Engineering graduate from the University of Bolton, focused on backend and data-intensive applications. I build ASP.NET Core/PostgreSQL APIs, React/TypeScript dashboards, analytical data models, SQL reporting layers and Python data pipelines.

I currently work in a safety-critical operational environment at Heathrow Rail, which shapes my interest in reliable operational systems, clear data models and analytics that support decision-making.

## Core Technologies

| Area | Technologies |
| --- | --- |
| Languages | C#, SQL, Python, TypeScript |
| Backend | ASP.NET Core, REST APIs, Dapper, Entity Framework Core, Npgsql |
| Frontend | React, TypeScript, Angular, Recharts |
| Data & Analytics | pandas, numpy, DuckDB, Power BI, Parquet, dimensional modelling, KPI / analytical modelling |
| Databases | PostgreSQL, SQL Server / relational databases, SQLite |
| Testing & Tooling | xUnit, Git, Docker / Docker Compose |

## Featured Projects

### [Airline Operations Intelligence Platform](https://github.com/Anas-RT/airline-operations-platform)

My main software engineering project: an actively developed full-stack operational analytics platform for airline performance data.

- Built around an ASP.NET Core Web API in C# with PostgreSQL, Dapper/Npgsql, typed DTOs and a controller -> service -> repository structure.
- Uses parameterised SQL against PostgreSQL reporting objects for KPI calculations, filtering, pagination and aggregated operational airline analytics.
- Includes a React/TypeScript dashboard with Recharts and reusable components for network overview and airline performance views.
- Includes PostgreSQL-backed xUnit repository integration tests for KPI calculations, filtering, ordering and pagination behaviour.
- Current status: core API and dashboard slices are implemented; Delay Severity, expanded testing, CI/CD, deployment and a complete automated ingestion pipeline are still planned or in progress.

### [Airline Operational Performance Analytics](https://github.com/Anas-RT/airline-delay-analysis)

The analytical and data-modelling foundation behind the newer airline platform, based on approximately 5.8 million historical flight records.

- Built a Python/pandas workflow for profiling, data-quality validation, cleaning, transformation and KPI engineering.
- Used DuckDB SQL to validate KPI logic and analyse airline, airport, route, time and delay-driver performance.
- Created Parquet outputs and a dimensional/star-schema model for Power BI reporting and downstream analysis.
- Feeds conceptually into the Airline Operations Intelligence Platform; the two repositories are connected portfolio stages rather than a fully automated production pipeline.

### [Maritime Port Congestion Analysis](https://github.com/Anas-RT/maritime-port-congestion-analysis)

A completed data pipeline and modelling project using NOAA AIS vessel-position data for the PANYNJ / New York and New Jersey port area.

- Processed approximately 10.85 million AIS vessel-position records with Python, pandas and numpy.
- Handled large daily files, schema checks, AIS sentinel values, vessel metadata cleaning and data-quality validation.
- Engineered movement features including time deltas, distance, speed, acceleration and movement state.
- Built Parquet-backed fact and dimension tables for vessel events, vessels, dates, locations and movement states.
- Current status: pipeline and modelling work are complete; a dashboard or final analysis layer has not been built yet.

### [ProMeet](https://github.com/Anas-RT/ProMeet)

An older university full-stack project that shows earlier .NET and Angular application work.

- Built with ASP.NET Core, Entity Framework Core, SQLite and REST API endpoints.
- Includes JWT authentication, relational database modelling and an Angular frontend.
- Useful as evidence of end-to-end full-stack development, while my current portfolio focus is more strongly backend, data modelling and operational analytics.

## Current Focus

- Building backend APIs over analytical PostgreSQL models.
- Improving SQL/data modelling for operational reporting and dashboard-ready KPI layers.
- Connecting Python data pipelines, BI analysis and full-stack application work into coherent operational analytics projects.
