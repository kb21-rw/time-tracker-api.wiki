This is the datbase schema for the project.

> Note: Every table should have createdAt and updatedAt timestamps (they are omitted from the diagram because they are universal)

```mermaid
erDiagram
    User ||--o{ UserWorkspace : has
    Workspace ||--o{ UserWorkspace : has
    Workspace ||--o{ WorkspaceInvitation : has
    Workspace ||--o{ Client : has
    Client ||--o{ Project : has
    User ||--o{ TimeLog : has
    Workspace ||--o{ TimeLog : has
    Project ||--o{ TimeLog : has

    User {
        uuid id
        string fullName
        string email
        string password
        string[] roles
    }

    Workspace {
        uuid id
        string name
    }

    WorkspaceInvitation {
        uuid id
        uuid workspaceId
        string email
        string token
    }

    UserWorkspace {
        uuid userId
        uuid workspaceId
        string role
    }

    Client {
        uuid id
        uuid workspaceId
        string name
    }

    Project {
        uuid id
        uuid clientId
        string name
    }

    TimeLog {
        uuid id
        uuid userId
        uuid workspaceId
        uuid projectId
        string description
        timestamp startDate
        timestamp endDate
        boolean manualEntry
    }
```