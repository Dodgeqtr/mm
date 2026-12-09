# mm

## Actual repository status

**Configuration-only repository.** This repository contains documentation, GitHub Actions, ignore rules and an example environment file, but no runnable JOJO application, business-slot engine, tests of live integration or deployed service.



## Integration requirements

The localhost addresses in `.env.example` refer to the machine running a client, not automatically to BOSS or TITAN on another device. Setting `REAL_MODE=1` or `SLOT_ROUTING_ENABLED=1` does not implement a service. A real integration requires its own source code, an authenticated endpoint, deployment configuration and measured integration tests.

Do not commit secrets or data. The CI below validates configuration/documentation only, **not** runtime availability.
