``` powershell
Scaffold-DbContext "Data Source=bit.uni-corvinus.hu;Initial Catalog=se_netflix;Persist Security Info=True;User ID=student2;Password=27E6E222!213;Trust Server Certificate=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context NetflixContext -Force
```

## Database schema

``` mermaid
erDiagram
    tv_show ||--o{ season : "has (fk_season_tv_show_id)"
    season |o--o{ view_summary : "viewed in (fk_view_summary_season_id)"
    movie |o--o{ view_summary : "viewed in (fk_view_summary_movie_id)"

    movie {
        bigint id PK
        datetimeoffset created_date
        datetimeoffset modified_date
        bit available_globally "nullable"
        varchar locale "nullable, max 10"
        nvarchar original_title "nullable, max 255"
        date release_date "nullable"
        bigint runtime "nullable"
        nvarchar title "max 255, idx with runtime"
    }

    tv_show {
        bigint id PK
        datetimeoffset created_date
        datetimeoffset modified_date
        bit available_globally "nullable"
        varchar locale "nullable, max 10"
        nvarchar original_title "nullable, max 255"
        date release_date "nullable"
        nvarchar title UK "max 255"
    }

    season {
        bigint id PK
        datetimeoffset created_date
        datetimeoffset modified_date
        nvarchar original_title "nullable, max 255"
        date release_date "nullable"
        bigint runtime "nullable"
        int season_number "nullable"
        nvarchar title "max 255, idx with runtime"
        bigint tv_show_id FK "nullable"
    }

    view_summary {
        bigint id PK
        datetimeoffset created_date
        datetimeoffset modified_date
        int cumulative_weeks_in_top10 "nullable"
        varchar duration "max 20"
        date start_date
        date end_date
        int hours_viewed
        int view_rank "nullable"
        int views "nullable"
        bigint movie_id FK "nullable"
        bigint season_id FK "nullable"
    }
```