# System Flow Chart
``` mermaid
---
config:
  theme: redux
  layout: dagre
  title: System Flow Chart
---
flowchart TD
    A(["Start"]) -. No Auth .-> D["PhoneNumber: String"]
    A -- No Auth --> n2["Post<br>api/v1/LoginWithNoAuth"]
    D -.-> n2
    n2 --> n3["User Exist"]
    n3 -- Yes --> n4["Return UserId"]
    n3 -- No --> n5["Add New User To UserTable"]
    n4 --> n7["Filled Circle"]
    n7 --> n8["Create ticket"]
    n8 -.-> n9["UserID: Int64,<br>TicketTypeID: Int64,<br>DepartmentID: Int64,<br>TicketStatusID: Int64,<br>Title: String,<br>Body: String,<br>Attachments: [string]"]
    n9 -.-> n10["Post<br>api/v1/ticket"]
    n10 --> n11["UserID Exist"] & n12["TicketTypeID Exist"] & n13["DepartmentID Exist"] & n14@{ label: "TicketStatusID<span style=\"padding-left:\">Exist</span>" }
    n14 -- No --> n16["Rrespond Error"]
    n14 -- Yes --> n17@{ label: "Create Ticket's NoSQL Document" }
    n13 -- No --> n16
    n13 -- Yes --> n17
    n12 -- No --> n16
    n12 -- Yes --> n17
    n11 -- No --> n16
    n11 -- Yes --> n17
    n17 --> n18["Return TrackCode"]
    n16 --> n19["Filled Circle"]
    n18 --> n19
    n8 --> n10
    n5 --> n4
    D@{ shape: braces}
    n2@{ shape: rounded}
    n3@{ shape: diam}
    n4@{ shape: rounded}
    n5@{ shape: rounded}
    n7@{ shape: f-circ}
    n8@{ shape: rect}
    n9@{ shape: braces}
    n10@{ shape: rounded}
    n11@{ shape: diam}
    n12@{ shape: diam}
    n13@{ shape: diam}
    n14@{ shape: diam}
    n16@{ shape: rounded}
    n17@{ shape: rounded}
    n18@{ shape: rounded}
    n19@{ shape: f-circ}
```

# SQL Chart

``` mermaid
---
config:
  theme: mc
  layout: dagre
---
erDiagram
	direction LR
	users_roles_relation {
		int user_id PK,FK "user-role"  
		int role_id PK,FK "user-role"  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	api_handlers_roles_relation {
		int api_handler_id PK,FK "handler-role"  
		int role_id PK,FK "handler-role"  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	api_handlers {
		int id PK "api_handlers id"  
		text handler  ""  
		text method  ""  
		text description  ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	ticket_types_roles_relation {
		int ticket_type_id PK,FK "type-role"  
		int role_id PK,FK "type-role"  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	users {
		int id PK "users id"  
		text username UK ""  
		text password  ""  
		int department_id FK ""  
		text created_at UK ""  
		text updated_at UK ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	ticket_types {
		int id PK "ticket_types id"  
		text title UK ""  
		text description  ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	ticket_priorities {
		int user_id PK,FK "priority-user"  
		int ticket_type_id PK,FK "priority-type"  
		int priority  ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	departments {
		int id PK "departments id"  
		text title UK ""  
		text description  ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	ticket_statuses {
		int id PK "ticket_statuses id"  
		text title UK ""  
		text description  ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}
	roles {
		int id PK "roles id"  
		text title UK ""  
		int status  "Active or not"  
		int deleted  "For soft delete"  
	}

	users}|--||departments:"belongs to"
	users||--o{ticket_priorities:"sets priority for"
	ticket_types||--o{ticket_priorities:"has priority"
	users||--o{users_roles_relation:"has roles"
	roles||--o{users_roles_relation:"has users"
	api_handlers||--o{api_handlers_roles_relation:"has roles"
	roles||--o{api_handlers_roles_relation:"can be handled by"
	ticket_types||--o{ticket_types_roles_relation:"has roles"
	roles||--o{ticket_types_roles_relation:"can be managed by"
```