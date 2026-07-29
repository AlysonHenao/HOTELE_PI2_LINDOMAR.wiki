### Context Diagram

```mermaid
flowchart TB

subgraph Users
    G["Guest"]
    A["Administrator"]
    E["Employee"]
end

subgraph System
    HMS["Lindomar Hotel Management System"]
end

subgraph External_Services
    AUTH["Authentication Service"]
    NOTIF["Notification Service"]
end

G -->|Browse Rooms<br/>Book Reservations| HMS
A -->|Manage Hotel Operations| HMS
E -->|Manage Assigned Tasks| HMS

HMS --> AUTH
HMS --> NOTIF
```