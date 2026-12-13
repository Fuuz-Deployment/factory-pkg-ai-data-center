# Factory Sim AI Data Center Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **AI data center (GB200 NVL72 pod)**
simulator (`ai-datacenter`), which is [Part 1, Factory Sim AI Data Center](https://marketplace.fuuz.com/apps/factory-sim-ai-data-center) and runs in Docker on your own computer.

An AI pod: 4 liquid-cooled NVIDIA GB200 NVL72 racks, CDUs, CRAHs, UPS and PUE. Data center power and cooling, where one failure shows everywhere.

The package adds 4 devices, 10 device subscriptions, 5 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim AI Data Center](https://marketplace.fuuz.com/apps/factory-sim-ai-data-center): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim AI Data Center@1.1.3.fuuz](Plant%20Sim%20AI%20Data%20Center@1.1.3.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **AI Data Center Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: sims: AI pod EPMS / BMS gateway (Modbus TCP), sims: AI pod Prometheus (HTTP Client), sims: AI pod ingest (HTTP Server on the gateway), sims: AI pod ingest client (posts into the HTTP Server)
- Screens: Plant Sim AI Data Center Dashboard
- Routes: AI Data Center Dashboard
- Data flows: simsAidcPoll, simsIngestHealth, simsDeviceDashboard, simsNativeSeed, simsAidcModbusLive
- Roles: Plant Simulators
- Device subscriptions: 10

Version 1.1.3. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
