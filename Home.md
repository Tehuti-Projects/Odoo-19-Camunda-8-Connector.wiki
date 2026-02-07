# Welcome to the Camunda Odoo Connector Wiki

Welcome to the official documentation for the **Camunda Odoo Connector** - a production-ready integration between Camunda 8 and Odoo 19 ERP.

## Quick Links

- [Home](Home) - This page
- [Getting Started](Getting-Started) - Installation and setup
- [Outbound Connector](Outbound-Connector) - Send data to Odoo
- [Inbound Connector](Inbound-Connector) - Receive data from Odoo (Polling & Deduplication)
- [Configuration](Configuration) - Detailed configuration options
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Features

### Outbound Connector (Camunda → Odoo)
| Operation | Description |
|-----------|-------------|
| CREATE | Create new records in any Odoo model |
| READ | Read records by IDs |
| SEARCH | Find records with domain filters |
| SEARCH_READ | Combined search and read |
| UPDATE | Update existing records |
| DELETE | Delete records |
| EXECUTE | Call custom Odoo methods |

### Inbound Connector (Odoo → Camunda)
| Mode | Description |
|------|-------------|
| **Polling (Primary)** | Periodic polling for changes with **Broker-Level Deduplication** |
| Webhook | HTTP POST events (Legacy/Advanced) |

## Key Concepts

### Exactly-Once Execution
The Inbound Connector is designed for maximum reliability. By using a unique ID generation strategy (`odoo-{model}-{recordId}-{eventType}`), we ensure that even in the event of a network glitch or server restart, Odoo events are processed exactly once by Camunda.

## Requirements

- **Camunda 8.9.0+** (Self-Managed or SaaS)
- **Odoo 19** with External API enabled
- **Java 21+** (for building from source)

## Support

- [GitHub Issues](../../issues) - Report bugs or request features
- [Camunda Forum](https://forum.camunda.io/) - Community support
- [Odoo Documentation](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html)
