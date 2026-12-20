[← Venkatesan’s projects](https://github.com/Venkat-3010#selected-projects)

# ConstructaIQ

**From construction documents to a project plan**

Our team built ConstructaIQ for the Azure AI Fest hackathon. A planner can upload a contract and blueprint, then review the schedule, staffing needs and risks together. I worked on the backend that connects uploaded documents to project records.

**My stack** · Python, FastAPI, SQLAlchemy, Alembic, Azure SQL, Azure Blob Storage

**Team stack** · Azure AI Document Intelligence, Azure AI Foundry, React, TypeScript, Three.js

![ConstructaIQ project dashboard with sample construction data](../assets/constructaiq.png)

*The team’s interface, shown with sample project data.*

## The problem behind the dashboard

Two projects can both have a file called `contract.pdf`. A planner might also upload a revised contract under the same name. The application needs to distinguish those files, make each one available for analysis and keep the results connected to the correct project.

![ConstructaIQ's onboarding form with separate inputs for the contract and blueprint](../assets/constructaiq-upload.png)

## My contribution

**Document uploads.** I integrated Azure Blob Storage into the document workflow. Each upload gets a path containing a cleaned project name, a unique identifier and the filename. This lets two files keep the same readable name without overwriting each other.

**Access for analysis.** The backend stores the blob path and can generate a time-limited, read-only URL for Document Intelligence. The stored reference outlives the temporary link, so the service can generate another link when it needs to read the document again.

**Project data.** I added the Azure SQL connection layer, database migrations and repositories for records including projects, documents, schedules and crew plans. The rest of the application can use those records across different views of the same project.

## What the team could show

In the hackathon workflow, a planner can move from source documents to a crew schedule and inspect a building preview. The viewer can use estimated geometry when details are missing. It serves as a planning aid, and the original drawing remains the reference for dimensions.

## Implementation links

- [My Azure SQL connection work](https://github.com/Venkat-3010/ConstructaIQ/commit/bf9b800476d74e6d31f29fbd47aa283ef498e159)
- [My schema and repository implementation](https://github.com/Venkat-3010/ConstructaIQ/commit/10e51184fc8cb061e8d8de51d32b9111a95c8805)
- [My PDF upload integration](https://github.com/Venkat-3010/ConstructaIQ/commit/0bdc5306744b82f76f403aa6d5ac2cf68d0eba62)
- [Team project and architecture](https://github.com/Venkat-3010/ConstructaIQ/tree/New_Enhancements)

[Next project · Daymark](daymark.md)
