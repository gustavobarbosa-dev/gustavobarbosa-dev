<img src="assets/hero.svg" alt="Gustavo Barbosa, Software Engineer" width="100%" />

### About

I build software across the whole stack, from low-level systems and algorithms to distributed backends, cloud infrastructure, machine learning and user-facing products.

I treat languages and frameworks as implementation details. The work is in understanding the problem, choosing the right boundaries and keeping the system simple enough to reason about as it grows.

### Approach

- Understand the problem before writing code.
- Small designs, explicit boundaries, predictable infrastructure.
- Measure first, then optimize.
- Code is read far more often than it is written.
- Every abstraction has to pay for itself.

### Technical Scope

| | |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, Go, Rust, C, C++, Java, Kotlin, C#, Swift, Dart, PHP, Ruby, Elixir, Scala, Haskell, Lua |
| **Architecture** | Distributed systems, microservices, event-driven design, DDD, clean architecture, CQRS, event sourcing |
| **Backend** | Node.js, NestJS, FastAPI, Django, Spring, .NET, Go services, gRPC, GraphQL, REST, WebSockets |
| **Frontend** | React, Next.js, Vue, Angular, Svelte, Tailwind, Three.js |
| **Mobile** | Flutter, Kotlin, Swift, React Native |
| **Data** | PostgreSQL, MySQL, MongoDB, Redis, SQLite, ETL pipelines, analytics |
| **Machine Learning** | PyTorch, TensorFlow, scikit-learn, LLM applications, RAG, agents |
| **Infrastructure** | AWS, GCP, Azure, Docker, Kubernetes, Terraform, Nginx, Linux, CI/CD, observability |
| **Games** | Unity, Unreal, Godot, game logic, simulation |

### System Design

A reference layout I start from for production systems.

```mermaid
flowchart LR
    U([Clients]) --> E[Edge / CDN]
    E --> G{API Gateway}
    G --> A[Auth]
    G --> S[Domain Services]
    G --> R[Realtime]
    S --> Q[(Event Bus)]
    Q --> W[Workers]
    Q --> AI[ML Inference]
    S --> DB[(PostgreSQL)]
    S --> C[(Redis)]
    W --> DL[(Data Lake)]
    DL --> AN[Analytics]
    AI --> S

    classDef n fill:#0d1117,stroke:#30363d,color:#c9d1d9
    classDef k fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
    class U,E,A,R,W,DB,C,DL,AN,Q,AI n
    class G,S k
```

### Selected Work

<!-- PROJECTS:START -->
<p align="center">
<a href="https://github.com/gustavobarbosa-dev/aedii-rotas-predio"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=aedii-rotas-predio&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=8b949e&text_color=8b949e" /></a>
<a href="https://github.com/gustavobarbosa-dev/PrimeVideo-API"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=PrimeVideo-API&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=8b949e&text_color=8b949e" /></a>
<a href="https://github.com/gustavobarbosa-dev/sistema-biblioteca"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=sistema-biblioteca&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=8b949e&text_color=8b949e" /></a>
<a href="https://github.com/gustavobarbosa-dev/SpaceInvaders"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=SpaceInvaders&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=8b949e&text_color=8b949e" /></a>
</p>
<!-- PROJECTS:END -->

### Contact

[gustavobarbosa.net@gmail.com](mailto:gustavobarbosa.net@gmail.com)
