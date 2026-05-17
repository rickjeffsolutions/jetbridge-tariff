# JetBridge Tariff
> Airlines hog the gate, airlines pay the gate — it's that simple and nobody built it until now

JetBridge Tariff instruments airport jet bridges with occupancy sensors and plugs directly into airline ops systems to levy dynamic congestion fees per minute of dwell time beyond contracted gate windows. It integrates with AODB and FIDS data streams to contextualize delays, distinguish carrier fault from ATC holds, and generate auditable invoices in real time. Airport revenue teams lose their minds in the best possible way when they see the first month's report.

## Features
- Real-time occupancy sensing with sub-second gate state transitions
- Fault attribution engine that correctly classifies delay origin across 14 distinct carrier and ATC event types
- Native AODB and FIDS integration with automatic schema negotiation
- Dynamic fee calculation with configurable tariff bands, grace periods, and burst multipliers — all auditable
- Invoice generation pipeline that produces regulator-ready PDFs before the jetway even retracts

## Supported Integrations
SITA Airport Management, AeroMACS Ground Network, Amadeus AirportConnect, Rockwell Collins AODB Gateway, FlightAware AeroAPI, GroundSync Pro, TowerBase, Stripe, Salesforce Revenue Cloud, IATA ONE Record API, TerminalIQ, VaultLedger

## Architecture
JetBridge Tariff is built as a set of independently deployable microservices — sensor ingestion, fault attribution, tariff calculation, and invoice emission — all communicating over a hardened internal event bus. Occupancy events are written to MongoDB for transactional integrity and fanned out to downstream consumers with sub-100ms latency under normal airport load. The tariff engine keeps the last 72 hours of gate state in Redis for long-term trend analysis and dispute resolution lookups. Every invoice is cryptographically signed at generation time and stored immutably; there is no edit history because there are no edits.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.