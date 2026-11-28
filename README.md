<div align="center">

<img src="assets/header.svg" alt="Gustavo Barbosa, Software Engineer" width="100%" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=1000&color=8B949E&center=true&vCenter=true&width=700&lines=systems+programming;distributed+backends;cloud+infrastructure;machine+learning;frontend+engineering" alt="" />

<br/>

<a href="mailto:gustavobarbosa.net@gmail.com"><img src="https://img.shields.io/badge/email-gustavobarbosa.net%40gmail.com-0d1117?style=flat-square&labelColor=161b22"/></a>
<img src="https://img.shields.io/badge/location-Rio_Grande_do_Sul%2C_Brazil-0d1117?style=flat-square&labelColor=161b22"/>
<img src="https://komarev.com/ghpvc/?username=gustavobarbosa-dev&style=flat-square&color=0d1117&label=views"/>

</div>

<br/>

<div align="center">
  <img src="assets/neofetch.svg" alt="profile" width="88%" />
</div>

<br/>

## About

Software engineer working across the whole stack: systems programming and algorithms, distributed backends, cloud infrastructure, machine learning and frontend.

Languages and frameworks are implementation details. I pick the tool that fits the problem, keep the design small, and measure before optimizing.

## Principles

- Understand the problem before writing code.
- Small designs, explicit boundaries, predictable infrastructure.
- Measure first, then optimize.
- Code is read far more often than it is written.
- Every abstraction has to pay for itself.

## Expertise

| Area | Technologies | Level |
| :--- | :--- | :---: |
| Systems & Architecture | Distributed systems, microservices, DDD, clean architecture, event sourcing, CQRS | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Backend | Node.js, NestJS, Go, Rust, Java / Spring, .NET, Python / FastAPI, gRPC, GraphQL | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Frontend | React, Next.js, Vue, Angular, Svelte, TypeScript, Tailwind, Three.js | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Mobile | Flutter, Kotlin, Swift, React Native | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Machine Learning | PyTorch, TensorFlow, scikit-learn, LLMs, RAG, agents | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Data | PostgreSQL, MongoDB, Redis, ETL pipelines, analytics | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Cloud & DevOps | AWS, GCP, Azure, Docker, Kubernetes, Terraform, CI/CD, observability | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Low-level | C, C++, Rust, concurrency, memory management, algorithms | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |
| Games | Unity, Unreal, Godot, game logic, simulation | <img src="https://img.shields.io/badge/MASTER-8957e5?style=for-the-badge"/> |

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,java,kotlin,go,rust,c,cpp,cs,php,ruby,swift,dart,lua,elixir,scala,haskell&perline=9" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,vue,nuxtjs,angular,svelte,html,css,sass,tailwind,redux,vite,webpack,threejs&perline=7" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=nodejs,express,nestjs,django,flask,fastapi,spring,dotnet,laravel,rails,graphql,bun,deno&perline=7" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=flutter,androidstudio,apple,unity,unreal,godot&perline=6" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,sqlite,prisma,supabase,firebase,tensorflow,pytorch,sklearn,anaconda&perline=6" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=aws,gcp,azure,docker,kubernetes,terraform,nginx,linux,bash,githubactions,vercel,netlify&perline=6" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=git,github,vscode,neovim,figma,postman,notion&perline=7" />

</div>

## System Design

Reference layout I start from for most production systems.

```mermaid
flowchart LR
    U([Clients<br/>web / mobile / games]) --> E[Edge / CDN]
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

    classDef core fill:#161b22,stroke:#58a6ff,color:#e6edf3
    classDef data fill:#161b22,stroke:#a371f7,color:#e6edf3
    classDef ai fill:#161b22,stroke:#f778ba,color:#e6edf3
    class U,E,G,A,S,R,W core
    class Q,DB,C,DL,AN data
    class AI ai
```

## Projects

<!-- PROJECTS:START -->
<div align="center">
<a href="https://github.com/gustavobarbosa-dev/aedii-rotas-predio"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=aedii-rotas-predio&description_lines_count=2&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9" /></a>
<a href="https://github.com/gustavobarbosa-dev/PrimeVideo-API"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=PrimeVideo-API&description_lines_count=2&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9" /></a>
<a href="https://github.com/gustavobarbosa-dev/SpaceInvaders"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=SpaceInvaders&description_lines_count=2&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9" /></a>
<a href="https://github.com/gustavobarbosa-dev/sistema-biblioteca"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=sistema-biblioteca&description_lines_count=2&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9" /></a>
<a href="https://github.com/gustavobarbosa-dev/State-and-Observer-patterns"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=State-and-Observer-patterns&description_lines_count=2&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9" /></a>
<a href="https://github.com/gustavobarbosa-dev/StudentsPerformanceFactors"><img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=gustavobarbosa-dev&repo=StudentsPerformanceFactors&description_lines_count=2&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9" /></a>
</div>
<!-- PROJECTS:END -->

## Metrics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=gustavobarbosa-dev&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=e6edf3&icon_color=58a6ff&text_color=8b949e&rank_icon=github" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=gustavobarbosa-dev&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=e6edf3&text_color=8b949e" />

<img src="https://streak-stats.demolab.com?user=gustavobarbosa-dev&theme=tokyonight&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=e6edf3" />

</div>

## Activity

<div align="center">
  <img src="profile-3d-contrib/profile-night-rainbow.svg" alt="Contribution graph" width="800" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="dist/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="dist/github-snake-dark.svg">
    <img alt="Contribution snake" src="dist/github-snake-dark.svg" width="800">
  </picture>
</div>

## Contact

<a href="mailto:gustavobarbosa.net@gmail.com"><img src="https://img.shields.io/badge/email-gustavobarbosa.net%40gmail.com-0d1117?style=flat-square&labelColor=161b22"/></a>
<a href="https://github.com/gustavobarbosa-dev?tab=repositories"><img src="https://img.shields.io/badge/github-repositories-0d1117?style=flat-square&labelColor=161b22"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8957e5,50:1f6feb,100:0d1117&height=110&section=footer" width="100%"/>
