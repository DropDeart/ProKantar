# ProKantar


**From the weighbridge to delivery, in one flow.** ProKantar is an operator-free weighbridge and shipment management SaaS for companies that weigh and dispatch bulk material: aggregate & quarries, ready-mix concrete, scrap & recycling, agriculture, logistics, construction sites, ports and warehouses.


🌐 **Live:** [prokantar.com.tr](https://prokantar.com.tr)


## How it works


1. **Truck arrives at the scale** → recognized by its license plate, weighed automatically, no operator needed.
2. **Weighing is matched to the shipment plan** → the e-waybill is drafted automatically.
3. **Exit weighing** → the waybill is finalized with the net weight and sent to the driver's phone.
4. **Delivery** → live tracking on the map; arrival, departure and delivery confirmations are processed automatically.


## Features


- **Weighbridge integration** — plate recognition, automatic entry/exit weighing, net weight calculation
- **Shipment planning** — vehicles, drivers and delivery stops; draft waybills prepared on publish
- **e-Waybill (e-İrsaliye)** — GİB-compliant UBL, sending via integrator or XML download, printable paper copy
- **Driver web app** — waybill link sent by push notification or SMS, no login required; stops confirmed one by one
- **Live vehicle tracking** — positions on the map, automatic arrival / departure / delivered events
- **Route & fuel preview** — distance, duration and fuel / cost estimate per vehicle model
- **Notifications** — draft, rejected and completed shipment alerts
- **Multi-tenant & role-based access** for companies, operators and drivers


## Architecture


Built on [BaseForge](https://github.com/DropDeart/BaseForge), my open-source .NET microservice framework. Each service is generated from a `spec.yaml` and extended with custom code.


| Service | Responsibility |
|---|---|
| `identity` | Central OAuth2 / OIDC identity (OpenIddict + ASP.NET Identity), users, roles, companies |
| `kantar` | Stations & weighbridges, weighings (with photos and audit log), materials, customers & delivery locations, shipments & stops, waybills, ERP links |
| `platform` | Shared fleet registry: carriers, drivers, vehicles, trailers, driver–vehicle assignments, devices |
| `tracking` | Live vehicle positions, arrival / departure / delivery events |
| `observability` | Serilog + Grafana Loki logging, correlation across services |


- Services talk to each other over **gRPC** and publish domain events via **RabbitMQ** (transactional outbox)
- Each service owns its **PostgreSQL** database
- Front end: **React + TypeScript**
- Everything runs in **Docker**; CI builds and tests on every push (GitHub Actions)
- `tools/simulate` — Python scripts that simulate shipments and seed a local company for end-to-end testing


## Tech stack


`.NET` · `ASP.NET Core` · `EF Core` · `Dapper` · `MediatR (CQRS)` · `gRPC` · `RabbitMQ` · `OpenIddict` · `PostgreSQL` · `React` · `TypeScript` · `Docker` · `Serilog` · `Grafana Loki`


## Author


Built and maintained by **Furkan Çınar** — [GitHub](https://github.com/DropDeart) · [LinkedIn](https://www.linkedin.com/in/furkanrecepcinar/)

