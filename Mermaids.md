# System Flow Chart
``` mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TD
 subgraph s1["Login Without Auth"]
        D["PhoneNumber: String<br>Cookie =&gt; ToketCaptcha"]
        n2["Post<br>api/v1/LoginWithNoAuth"]
        n3["User Exist"]
        n4["Return UserId"]
        n5["Add New User To UserTable"]
        n54["Get<br>api/v1/GetCaptcha"]
        n55["CaptchaId: Int64,<br>CaptchaImage: String (Base64)"]
        n56["Return Captcha Json"]
        n57["CaptchaId: Int64,<br>Captcha: String"]
        n58["Set Cookie"]
        n59["Return Succes Status"]
  end
 subgraph s2["Create Ticket"]
        n8["Create ticket"]
        n9["UserID: Int64,<br>TicketTypeID: Int64,<br>DepartmentID: Int64,<br>TicketStatusID: Int64,<br>Title: String,<br>Body: String,<br>Attachments: [string],<br>Cookie: CaptchaToken"]
        n10["Post<br>api/v1/ticket"]
        n11["UserID Exist"]
        n12["TicketTypeID Exist"]
        n13["DepartmentID Exist"]
        n14@{ label: "TicketStatusID<span style=\"padding-left:\">Exist</span>" }
        n16["Rrespond Error"]
        n17@{ label: "Create Ticket's NoSQL Document" }
        n18["Return TrackCode"]
  end
 subgraph s3["Get Token"]
        n20["PhoneNumber: String"]
        n21["Post<br>api/v1/GetTempToken"]
        n22["Return token"]
  end
 subgraph s4["Login With token"]
        n27@{ label: "<span style=\"padding-left:\">Get<br>api/v1/Login?Token=</span>" }
        n30["Token Valid"]
        n31["Return Error"]
        n32["Generate JWT token"]
        n33["Set cookie"]
        n34["Return success status,<br>Return Cookie"]
  end
 subgraph s5["Management Tickets"]
        n36["manage On Ticket"]
        n37["Read"]
        n38["Post<br>api/v1/GetTickets"]
        n39["PageSize: Int64,<br>PageNumber: Int64,<br>Order: String,<br>Filter:<br>{<br>TicketStatusId: Int64,<br>DepartmentId: Int64,<br>UserId: Int64,<br>TicketTypeId: Int64,<br>}"]
        n40["[] {Ticket}"]
        n41["TicketId: String"]
        n42["Post<br>api/v1/GetTicket"]
        n43["{Ticket}"]
        n45["Write"]
        n46["Change status"]
        n47["Add Chat"]
        n48["Post<br>api/v1/CloseTicket"]
        n49["TicketId: String"]
        n50["Post<br>api/v1/AddChat"]
        n51["TicketId: String,<br>SenderId: Int64,<br>Massage: String,<br>Attachments: [] String"]
        n52["Return Succes Status"]
        n53["Return Succes Status"]
  end
 subgraph s6["Read By TrackCode"]
        n60["Enter TrackCode"]
        n61["TrackCode: String<br>Cookie =&gt; CaptchaToken"]
        n62["Post<br>api/v1/GetTicketByTrackCode"]
        n63["Check TrackCode"]
        n64["Return Ticket"]
        n65@{ label: "<span style=\"padding-left:\">TicketId: String,<br>SenderId: Int64,<br>Massage: String,<br>Attachments: [] String</span>" }
        n66["Post<br>api/v1/AddChat"]
        n67["Return Succes status"]
  end
    D -.-> n2
    n2 --> n3
    n3 -- Yes --> n4
    n3 -- No --> n5
    n9 -.-> n10
    n10 --> n11 & n12 & n13 & n14
    n14 -- No --> n16
    n14 -- Yes --> n17
    n13 -- No --> n16
    n13 -- Yes --> n17
    n12 -- No --> n16
    n12 -- Yes --> n17
    n11 -- No --> n16
    n11 -- Yes --> n17
    n17 --> n18
    n16 -.-> n19["Filled Circle"]
    n18 -.-> n19
    n5 --> n4
    n8 -.-> n9
    A(["Start"]) -. No Auth .-> n54
    A -. With Auth On Depended .-> n20
    n20 --> n21
    n21 --> n22
    n26@{ label: "It's' only for Servers" } --> s3
    n4 -.-> n28["Untitled Node"]
    n28 -.-> n8
    n22 -.-> n29["Untitled Node"]
    n29 --> n27
    n27 --> n30
    n30 -- No --> n31
    n30 -- Yes --> n32
    n32 --> n33
    n33 --> n34
    n34 -.-> n35["Untitled Node"]
    n31 -.-> n35
    n35 -- Role: Admin --> n36
    n36 --> n37 & n45
    n37 -.-> n39 & n41
    n39 -.-> n38
    n38 -.-> n40
    n41 -.-> n42
    n42 -.-> n43
    n45 --> n46 & n47
    n46 -.-> n49
    n49 -.-> n48
    n47 -.-> n51
    n51 -.-> n50
    n48 --> n52
    n50 --> n53
    n54 --> n55
    n55 --> n56
    n56 --> n57
    n57 --> n58
    n58 --> n59
    n59 --> D
    n19 --> n60
    n60 --> n61
    n61 --> n62
    n62 --> n63
    n63 --> n64
    n64 --> n65
    n65 --> n66
    n66 --> n67
    D@{ shape: braces}
    n2@{ shape: rounded}
    n3@{ shape: diam}
    n4@{ shape: rounded}
    n5@{ shape: rounded}
    n55@{ shape: braces}
    n57@{ shape: braces}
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
    n20@{ shape: braces}
    n21@{ shape: rounded}
    n22@{ shape: rounded}
    n27@{ shape: rounded}
    n30@{ shape: diam}
    n31@{ shape: rounded}
    n32@{ shape: rounded}
    n33@{ shape: rounded}
    n34@{ shape: rounded}
    n36@{ shape: rounded}
    n38@{ shape: rounded}
    n39@{ shape: braces}
    n40@{ shape: braces}
    n41@{ shape: braces}
    n42@{ shape: rounded}
    n43@{ shape: braces}
    n48@{ shape: rounded}
    n49@{ shape: braces}
    n50@{ shape: rounded}
    n51@{ shape: braces}
    n52@{ shape: rounded}
    n53@{ shape: rounded}
    n61@{ shape: braces}
    n65@{ shape: braces}
    n66@{ shape: rounded}
    n67@{ shape: rounded}
    n19@{ shape: f-circ}
    n26@{ shape: tag-doc}
    n28@{ shape: f-circ}
    n29@{ shape: f-circ}
    n35@{ shape: f-circ}
    style s2 color:none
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