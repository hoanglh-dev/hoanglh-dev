![Le Huy Hoang · Full-Stack .NET Developer · Ho Chi Minh City, Vietnam](./header.svg)

[**Portfolio ↗**](https://hoanglh.id.vn/) &nbsp; · &nbsp; [**CV ↗**](https://raw.githubusercontent.com/hoanglh-dev/portfolio/main/public/cv.pdf) &nbsp; · &nbsp; [LinkedIn ↗](https://www.linkedin.com/in/huy-hoang-le-03b57b353/) &nbsp; · &nbsp; [Email](mailto:lhuyhoang18903@gmail.com)

Full-stack .NET developer in Ho Chi Minh City with 1.5+ years in production: **C# / ASP.NET Core** APIs, EF Core and MySQL, plus **Next.js / TypeScript** frontends. I own features end to end - design, implementation, testing and review - and work closely with frontend teams.

## Skills

- **Backend**: C#, .NET / ASP.NET Core, Clean Architecture, EF Core, LINQ, REST APIs, JWT, SignalR, WCF, background services
- **Data**: MySQL, SQL Server, schema design, indexing, EF Core migrations, in-memory caching
- **Cloud & DevOps**: Azure (Blob Storage, Service Bus, Key Vault, VMs), Cloudflare Workers / D1 / R2, Docker, Kubernetes (k3s), GitHub Actions
- **Frontend**: React, Next.js, TypeScript, Tailwind CSS

## Selected work

### [VisionLab](https://visionlab.ai.vn/) · Freelance project

Publishing platform for a university research lab: a Next.js dashboard for publications, members and news, and the API behind it. The API started as ASP.NET Core + EF Core / MySQL and now runs on Cloudflare Workers with Hono, D1 and R2. The repository keeps the [original ASP.NET Core controllers](https://github.com/hoanglh-dev/visionlab_api/tree/main/dotnet/API/Controllers) and MySQL schema next to the Worker, so both sides of the migration are readable.

[Browse the frontend](https://github.com/hoanglh-dev/visionlab_client) &nbsp; · &nbsp; [Explore the API](https://github.com/hoanglh-dev/visionlab_api) &nbsp; · &nbsp; [See how the publication editor works](https://github.com/hoanglh-dev/visionlab_client/blob/main/pages/admin/publications/index.tsx)

### [dotnet-clean-arch-api](https://github.com/hoanglh-dev/dotnet-clean-arch-api) · .NET sample

A Clean Architecture ASP.NET Core API: layered projects, EF Core with SQLite, JWT authentication, xUnit tests, GitHub Actions CI and Docker. The [product update flow](https://github.com/hoanglh-dev/dotnet-clean-arch-api) keeps an invalid stock update from corrupting the record.

### [Portfolio](https://github.com/hoanglh-dev/portfolio) · Frontend project

React Three Fiber connects a 3D scene to scroll position. The [scroll controller](https://github.com/hoanglh-dev/portfolio/blob/main/components/PhoenixScroller.tsx) shows how the animation follows the reader through the page.

## Experience

**[Juvenis Maxime](https://jsp.juvenismaxime.com/)** · Full-Stack Developer · Jul 2026 – Present<br>
Career-simulation platform with a Next.js frontend and an ASP.NET Core 9 Clean Architecture API (EF Core + MySQL). I co-built the mission and assessment flow - answer validation, scoring, leaderboards - and integrated Azure Blob Storage and Azure Service Bus background workers.

**VINX Vietnam** · Full-Stack Developer · POS4U · Jul 2025 – Jun 2026<br>
Maintained the POS4U retail payment system (58 solutions, ~6,400 C# files) for Japanese store deployments. Implemented asynchronous terminal-to-back-office sync with Azure Queue and Blob Storage, kept WCF services and background tasks responsive, wrote unit tests and root-cause reports, and coordinated fixes with engineering teams in Japan.

## Education

**FPT University** · Bachelor of Software Engineering · 2021 – 2025

## Languages

Vietnamese (native) · English (upper-intermediate, TOEIC 705)
