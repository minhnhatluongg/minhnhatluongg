# Luong Minh Nhat

**Backend Developer · C# & .NET** · Ho Chi Minh City, Vietnam

[Portfolio](https://minhnhatluong.win-tech.vn) · [minhnhatluongwork@gmail.com](mailto:minhnhatluongwork@gmail.com) · [Facebook](https://www.facebook.com/minhnhatluongne)

At **WinTech - LOT Software**, I build APIs for ERP systems with ASP.NET Core and SQL Server. I keep business rules separate from database code so I can change how a workflow runs without rewriting how it stores data.

I'm open to collaborating on .NET projects, especially those involving distributed systems and API performance.

## Selected projects

### [WinTech AI Catalog](https://github.com/minhnhatluongg/wintech-ai-catalog) · Invoice processing

This .NET service builds product and business partner catalogs from purchase and sales invoices. I integrated a language model to categorize line items and used text embeddings to [identify potential duplicates](https://github.com/minhnhatluongg/wintech-ai-catalog/blob/main/ai-danh-muc/src/Catalog.Api/CatalogPipeline.cs) when buyers and sellers use different names for the same product.

`.NET 8` `PostgreSQL` `Nexa LLM` `BGE-M3`

### [E-LaptopShop](https://github.com/minhnhatluongg/E-LaptopShop) · E-commerce API

Customers can pay for orders with a digital wallet, apply coupons, and earn loyalty points. The [wallet service](https://github.com/minhnhatluongg/E-LaptopShop/blob/master/E-LaptopShop.Application/Services/Implementations/WalletService.cs) records top-ups, payments, and refunds so customers can review their transaction history.

`ASP.NET Core` `Entity Framework Core` `SQL Server` `MediatR`

### [DocFlow](https://github.com/minhnhatluongg/doc-flow) · Document storage API

The [upload endpoint](https://github.com/minhnhatluongg/doc-flow/blob/main/services/gateway-api/src/DocFlow.Gateway.Api/Features/Documents/DocumentEndpoints.cs) checks the file type and detects duplicate content. If a client retries an upload, the API returns the existing document. It stores files in S3-compatible storage and keeps their metadata in PostgreSQL.

`ASP.NET Core` `PostgreSQL` `S3` `Docker Compose`

## Technical skills

| Area | Technologies |
| --- | --- |
| Backend | C#, .NET, ASP.NET Core, Entity Framework Core, MediatR |
| Architecture | Clean Architecture, CQRS |
| Databases | SQL Server, PostgreSQL, MySQL |
| Frontend | TypeScript, JavaScript, React |
| Development tools | Git, GitHub, Docker |

I'm currently exploring Redis for caching, RabbitMQ and Kafka for messaging, and Kubernetes for container orchestration.

## GitHub contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/minhnhatluongg/minhnhatluongg/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/minhnhatluongg/minhnhatluongg/output/github-contribution-grid-snake.svg" alt="Animated contribution graph for Luong Minh Nhat on GitHub" width="100%" />
</picture>
