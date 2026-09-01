### User Stories

- **User story 1:**

    As a customer, so I can receive my tickets, I want to provide my contact information.


- **User story 2:**

    As a customer, so I can decide which movie I want to watch, I want to see a list of movies.


- **User story 3:**

    As an admin, so I can manage the movies shown at the cinema, I want to update the list of movies.

### Domain Entities

1. **Customer**
    - FirstName --> String
    - LastName --> String
    - Email --> String
    - ID --> Int
    - createdAt --> DateTime
    - updatedAt --> DateTime

2. **Ticket**
    - Price --> Decimal
    - ID --> int
    - createdAt --> DateTime
    - updatedAt --> DateTime

3. **Cinema**
    - ID --> int
    - createdAt --> DateTime
    - updatedAt --> DateTime

4. **Movie**
    - Title --> String
    - Director --> String
    - ReleaseYear --> int
    - ID --> int
    - createdAt --> DateTime
    - updatedAt --> DateTime


5. **Screen**
    - ID --> int
    - ScreenNumer --> int
    - createdAt --> DateTime
    - updatedAt --> DateTime

6. **Showing**
    - ID --> int
    - StartTime --> DateTime
    - createdAt --> DateTime
    - updatedAt --> DateTime

7. **Admin**
    - ID --> int
    - Name --> String
    - Email --> String
    - createdAt --> DateTime
    - updatedAt --> DateTime

### relationships

| One side | Many side | FK lives on |
|---|---|---|
| Customer | Ticket | Ticket.customerId |
| Cinema | Screen | Screen.cinemaId |
| Movie | Showing | Showing.movieId |
| Screen | Showing | Showing.screenId |
| Showing | Ticket | Ticket.showingId |

```mermaid
erDiagram
    CUSTOMER ||--o{ TICKET : "has"
    CINEMA ||--o{ SCREEN : "has"
    MOVIE ||--o{ SHOWING : "scheduled as"
    SCREEN ||--o{ SHOWING : "hosts"
    SHOWING ||--o{ TICKET : "sold for"

    CUSTOMER {
        int ID
        string FirstName
        string LastName
        string Email
        datetime createdAt
        datetime updatedAt
    }

    TICKET {
        int ID
        decimal Price
        int customerId
        int showingId
        datetime createdAt
        datetime updatedAt
    }

    CINEMA {
        int ID
        datetime createdAt
        datetime updatedAt
    }

    SCREEN {
        int ID
        int ScreenNumber
        int cinemaId
        datetime createdAt
        datetime updatedAt
    }

    MOVIE {
        int ID
        string Title
        string Director
        int ReleaseYear
        datetime createdAt
        datetime updatedAt
    }

    SHOWING {
        int ID
        datetime StartTime
        int movieId
        int screenId
        datetime createdAt
        datetime updatedAt
    }

    ADMIN {
        int ID
        string Name
        string Email
        datetime createdAt
        datetime updatedAt
    }

```