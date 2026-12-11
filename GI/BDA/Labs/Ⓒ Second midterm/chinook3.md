
``` powershell
Scaffold-DbContext "Data Source=bit.uni-corvinus.hu;Initial Catalog=se_chinook;Persist Security Info=True;User ID=student1;Password=27E6E222!213;Trust Server Certificate=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context ChinookContext -Force
```
## Database schema

``` mermaid
erDiagram
%% Relationships
    Album ||--o{ Artist : "ArtistId"
    Customer ||--o{ Employee : "SupportRepId"
    Employee ||--o{ Employee : "ReportsTo"
    Follows ||--o{ Users : "Followed_user_id"
    Follows ||--o{ Users : "Following_user_id"
    Invoice ||--o{ Customer : "CustomerId"
    InvoiceLine ||--o{ Invoice : "InvoiceId"
    InvoiceLine ||--o{ Track : "TrackId"
    PlaylistTrack ||--o{ Playlist : "PlaylistId"
    PlaylistTrack ||--o{ Track : "TrackId"
    Posts ||--o{ Users : "User_id"
    Track ||--o{ Album : "AlbumId"
    Track ||--o{ Genre : "GenreId"
    Track ||--o{ MediaType : "MediaTypeId"
```





``` mermaid
erDiagram
    Artist {
        int ArtistId PK
        nvarchar Name
    }

    Album {
        int AlbumId PK
        nvarchar Title
        int ArtistId FK
    }

    Customer {
        int CustomerId PK
        nvarchar FirstName
        nvarchar LastName
        nvarchar Company
        nvarchar Address
        nvarchar City
        nvarchar State
        nvarchar Country
        nvarchar PostalCode
        nvarchar Phone
        nvarchar Fax
        nvarchar Email
        int SupportRepId FK
    }

    Employee {
        int EmployeeId PK
        nvarchar LastName
        nvarchar FirstName
        nvarchar Title
        int ReportsTo FK
        datetime BirthDate
        datetime HireDate
        nvarchar Address
        nvarchar City
        nvarchar State
        nvarchar Country
        nvarchar PostalCode
        nvarchar Phone
        nvarchar Fax
        nvarchar Email
    }

    Follows {
        int Following_user_id PK,FK
        int Followed_user_id PK,FK
        datetime Created_at
    }

    Genre {
        int GenreId PK
        nvarchar Name
    }

    Invoice {
        int InvoiceId PK
        int CustomerId FK
        datetime InvoiceDate
        nvarchar BillingAddress
        nvarchar BillingCity
        nvarchar BillingState
        nvarchar BillingCountry
        nvarchar BillingPostalCode
        numeric Total
    }

    InvoiceLine {
        int InvoiceLineId PK
        int InvoiceId FK
        int TrackId FK
        numeric UnitPrice
        int Quantity
    }

    MediaType {
        int MediaTypeId PK
        nvarchar Name
    }

    Playlist {
        int PlaylistId PK
        nvarchar Name
    }

    PlaylistTrack {
        int PlaylistId PK,FK
        int TrackId PK,FK
    }

    Posts {
        int ID PK
        varchar Title
        nvarchar Body
        int User_id FK
        bit status
        datetime Created_at
    }

    Track {
        int TrackId PK
        nvarchar Name
        int AlbumId FK
        int MediaTypeId FK
        int GenreId FK
        nvarchar Composer
        int Milliseconds
        int Bytes
        numeric UnitPrice
    }

    Users {
        int ID PK
        varchar Username
        varchar Role
        datetime Created_at
    }

    %% Relationships
    Album ||--o{ Artist : "ArtistId"
    Customer ||--o{ Employee : "SupportRepId"
    Employee ||--o{ Employee : "ReportsTo"
    Follows ||--o{ Users : "Followed_user_id"
    Follows ||--o{ Users : "Following_user_id"
    Invoice ||--o{ Customer : "CustomerId"
    InvoiceLine ||--o{ Invoice : "InvoiceId"
    InvoiceLine ||--o{ Track : "TrackId"
    PlaylistTrack ||--o{ Playlist : "PlaylistId"
    PlaylistTrack ||--o{ Track : "TrackId"
    Posts ||--o{ Users : "User_id"
    Track ||--o{ Album : "AlbumId"
    Track ||--o{ Genre : "GenreId"
    Track ||--o{ MediaType : "MediaTypeId"
```
