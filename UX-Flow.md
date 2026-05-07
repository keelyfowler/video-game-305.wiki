# UX Flow
## Purpose
The UX Flow section in developer documentation outlines how users interact with an application in a clear and structured way, helping ensure a smooth and intuitive experience. It describes the sequence of user actions, expected system responses, and how different screens or features behave based on user input. By mapping out the full user journey—including edge cases and error scenarios—it enables developers to build consistent, reliable, and user-friendly interfaces.  

This section also serves as a connection between design and development, ensuring that the implemented functionality aligns with the intended user experience. By providing a shared understanding across teams, it supports better collaboration and helps ensure the final product meets both usability and functional requirements. Ultimately, the UX Flow section guides developers in creating applications that are intuitive, responsive, and aligned with user needs.

## Wireframes

| Login | Login (cont.) | Login (cont.) |
|---|---|---|
| ![Login screen 1](images/ss_login1.png) | ![Login screen 2](images/ss_login2.png) | ![Login screen 3](images/ss_login3.png) |

| Feed | Search | Game Info |
|---|---|---|
| ![Feed](images/ss_feed.png) | ![Search](images/ss_search.png) | ![Game info](images/ss_game1.png) |

| Game Info (cont.) | Write Review | AI Recommendations |
|---|---|---|
| ![Game info 2](images/ss_game2.png) | ![Review](images/ss_review.png) | ![AI recommendations](images/ss_ai.png) |

## App Screen Flow

The golden path runs: **Sign Up / Login > Profile Creation > Feed / Search > Game Info > Write Review**

```mermaid
flowchart TD
    A([App Launch]) --> B{Logged in?}
    B -- No --> C[Login / Sign-Up Screen]
    B -- Yes --> G[Home / Feed Page]

    C --> D{New user?}
    D -- Yes --> E[Profile Creation Page]
    D -- No --> G

    E --> G

    G --> H[Search Page]
    G --> I[Profile View]
    G --> J[NPS Survey]

    H --> K[Game Info Page]
    K --> L[Game Review Page]
    K --> M[Add to Favorites]

    L --> G

    G --> N[Recommended Games Page]

    I --> O[Edit Profile Page]
    O --> I

    J --> G
```

