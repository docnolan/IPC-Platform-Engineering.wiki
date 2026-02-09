# IPC Platform Engineering
# Overview and Strategic Context

**Document Version:** 5.0  
**Last Updated:** January 27, 2026  
**Author:** Platform Engineering Team  
**Target Audience:** Engineering Leadership, Management  
**Classification:** Pre-Sales Technical Demonstration  
**Build Timeline:** 30 Days

---

# Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Value Proposition](#2-business-value-proposition)
3. [The Three Pillars](#3-the-three-pillars)
4. [Architecture Overview](#4-architecture-overview)
5. [Repository Structure](#5-repository-structure)
6. [Key Azure Resources](#6-key-azure-resources)

---

# 1. Executive Summary

## 1.1 What This PoC Demonstrates

This proof of concept demonstrates a **Platform Engineering approach to Industrial PC lifecycle management**. The solution transforms how IPCs are built, deployed, monitored, and maintained throughout their operational life inside control panels and test stands.

**Core Capabilities:**

| Capability | Traditional Approach | Platform Engineering Approach |
|------------|---------------------|------------------------------|
| IPC Provisioning | Manual Windows install, 4-8 hours per unit | Automated golden image deployment, <30 minutes |
| Security Hardening | Manual checklist, inconsistent | CIS Benchmark automated, 100% consistent |
| Compliance | Point-in-time audits, manual evidence | Continuous compliance, automated reporting |
| Software Updates | Truck roll or remote desktop | GitOps push from Azure DevOps |
| Monitoring | Reactive (customer calls) | Proactive (Operation Center sees issues first) |
| Data Collection | Custom per-project | Standardized containerized collectors |

## 1.2 The Five Production Workloads

Beyond the core IPC platform, this PoC demonstrates five containerized workloads that create recurring revenue opportunities. These are **production-ready services** designed to ship with customer panels:

1. **OPC-UA to Cloud Gateway** - Connect any PLC to any cloud without modifying automation code
2. **Test Stand Data Collector** - Automatically upload test results with full traceability
3. **Panel Health Monitoring** - Proactive alerting before customers experience problems
4. **Compliance Audit Log Forwarder** - CMMC/NIST-ready audit trail to Azure
5. **Edge Anomaly Detection** - Local ML inference for predictive maintenance

> **Note:** The PoC also includes five **simulators** that generate realistic industrial data for demonstration purposes. These simulators are placeholders for actual production equipment (PLCs, test systems, vision systems) and are not intended for customer deployment. See [Section 5.3](#53-component-descriptions) for details.

## 1.3 Key Metrics

| Metric | Value |
|--------|-------|
| NIST 800-171 Controls Addressed | 72% (technical controls) |
| CMMC Level 2 Practices Covered | 68% (technical practices) |
| Image Build Time | ~45 minutes (automated) |
| Deployment to Arc-Connected | <10 minutes |
| Zero Stored Secrets | Workload Identity Federation |

## 1.4 The Business Problem

The organization generates revenue primarily through project-based control panel and test stand fabrication. Once equipment ships, the revenue relationship ends until the next project. This creates several challenges:

| Challenge | Impact |
|-----------|--------|
| **Revenue stops at the loading dock** | No recurring income from deployed equipment |
| **Reactive support model** | IPC learns about problems when customers call angry |
| **Compliance is manual** | Days of evidence gathering for each CMMC/NIST audit |
| **Inconsistent provisioning** | 4-8 hours per IPC, tribal knowledge required |
| **No competitive moat** | Competitors offering "smart" connected solutions |

## 1.5 The Platform Engineering Solution

**Every IPC we ship becomes a managed, monitored, compliant edge platform—connected to Azure from day one.**

This transforms the business model:

| Before | After |
|--------|-------|
| One-time panel sale | Panel sale + monthly platform subscription |
| Reactive support calls | Proactive monitoring (Operation Center sees issues first) |
| Manual compliance audits | Continuous compliance with on-demand reporting |
| 4-8 hour manual provisioning | 30-minute automated deployment |
| No post-sale visibility | Full telemetry and health dashboards |

---

# 2. Business Value Proposition

## 2.1 Problem Statement

We build world-class control panels and test stands. But after equipment ships, several challenges emerge:

**Challenge 1: Visibility Ends at the Loading Dock**
- No insight into deployed panel health
- Problems discovered when customers call upset
- No usage data for product improvement

**Challenge 2: Compliance is a Manual Burden**
- Defense and pharmaceutical customers require CMMC/NIST compliance
- Manual documentation for every audit
- Inconsistent hardening across projects

**Challenge 3: No Recurring Revenue**
- Panels are a one-time sale
- Support is reactive and costly
- Competitors offering "smart" alternatives

**Challenge 4: Provisioning is Slow and Error-Prone**
- Each IPC configured manually
- Tribal knowledge required
- Inconsistent configurations cause field issues

## 2.2 The Solution

**Every IPC we ship becomes a managed, monitored, compliant edge platform—connected to Azure from day one.**

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                         IPC PLATFORM ENGINEERING                               │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                    │
│   │   BEFORE     │    │    DURING    │    │    AFTER     │                    │
│   │              │    │              │    │              │                    │
│   │ Golden Image │───►│  Deployment  │───►│  Operations  │                    │
│   │   Pipeline   │    │   via Arc    │    │  & Monitoring│                    │
│   │              │    │              │    │              │                    │
│   │ • Packer     │    │ • Arc-enabled│    │ • GitOps     │                    │
│   │ • CIS Harden │    │ • Zero-touch │    │ • Dashboards │                    │
│   │ • Compliance │    │ • Consistent │    │ • Alerts     │                    │
│   └──────────────┘    └──────────────┘    └──────────────┘                    │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

## 2.3 Revenue Model Opportunities

| Offering | Revenue Type | Description |
|----------|--------------|-------------|
| Hardened IPC Platform | One-time | Included in panel price, faster delivery |
| Cloud Connectivity | Monthly subscription | Remote monitoring, OTA updates |
| Compliance Reporting | Annual subscription | Audit-ready documentation on demand |
| Proactive Support | Monthly subscription | We monitor before customers call |
| Data Analytics | Per-project | Test result dashboards, trend analysis |


| Engineering Culture ("Make Things Happen") | Aligns with building the PoC independently |
| Microsoft Partnership | Our Gold status makes the Azure-based PoC a low-friction adoption |
| Industrial PC Market ($17B) | Confirms the Total Addressable Market is massive |

---

# 3. The Three Pillars

This PoC demonstrates three strategic capabilities that form the platform foundation:

## 4.1 Pillar 1: Automated Provisioning

**Problem:** Each IPC is manually configured, taking 4-8 hours with inconsistent results.

**Solution:** Packer-based golden images with security hardening baked in.

| Metric | Traditional | Platform Engineering |
|--------|-------------|---------------------|
| Provisioning time | 4-8 hours | <30 minutes |
| Configuration consistency | Variable | 100% identical |
| Security baseline | Manual checklist | Automated CIS Benchmark |
| Audit trail | None | Git-versioned, timestamped |

**Demo proof point:** Show the Packer template, explain CIS hardening, demonstrate pipeline trigger.

---

## 4.2 Pillar 2: Compliance as a Service

**Problem:** Defense and pharmaceutical customers require CMMC/NIST 800-171 compliance. Evidence gathering takes days per audit.

**Solution:** Continuous compliance monitoring with audit-ready reporting.

| Metric | Traditional | Platform Engineering |
|--------|-------------|---------------------|
| Audit log retention | Local (easily lost) | Azure (90-day, tamper-proof) |
| Evidence generation | Days of manual work | Single KQL query |
| Compliance visibility | Point-in-time snapshots | Real-time dashboards |
| Control coverage | Unknown | 72% of NIST 800-171 technical controls |

**Demo proof point:** Show the Azure Monitor Workbook with live security events and NIST control mapping.

---

## 4.3 Pillar 3: Zero-Touch Updates

**Problem:** Updating software on deployed panels requires truck rolls or risky remote desktop sessions.

**Solution:** GitOps-based deployment where code changes automatically flow to edge devices.

| Metric | Traditional | Platform Engineering |
|--------|-------------|---------------------|
| Update method | Truck roll / RDP | Git commit |
| Update time | Hours to days | <10 minutes |
| Rollback capability | Manual, error-prone | Git revert |
| Change tracking | Informal | Full audit trail |

**Demo proof point:** Live demo—create a PR, approve it, watch the pipeline build, see Flux deploy to the cluster.

---

# 5. Architecture Overview

## 5.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                  AZURE CLOUD                                    │
│                                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                 │
│  │  Azure DevOps   │  │   Azure Arc     │  │  Azure Monitor  │                 │
│  │  • Git Repos    │  │  • Kubernetes   │  │  • Log Analytics│                 │
│  │  • CI/CD        │  │  • GitOps/Flux  │  │  • Workbooks    │                 │
│  │  • Work Items   │  │                 │  │                 │                 │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘                 │
│           │                    │                    │                           │
│  ┌────────▼────────┐  ┌────────▼────────┐  ┌────────▼────────┐                 │
│  │ Container       │  │  Azure IoT Hub  │  │  Azure Blob     │                 │
│  │ Registry (ACR)  │  │  (Telemetry)    │  │  Storage        │                 │
│  └────────┬────────┘  └────────┬────────┘  └─────────────────┘                 │
│           │                    │                                                │
└───────────┼────────────────────┼────────────────────────────────────────────────┘
            │                    │
            │  Outbound HTTPS    │  Outbound MQTT/AMQP
            │  (No inbound!)     │  (No inbound!)
            ▼                    ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           INDUSTRIAL PC (Edge)                                  │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  Windows 10 IoT Enterprise LTSC 2021 (Packer Golden Image)                │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  AKS Edge Essentials (K3s)                                          │  │ │
│  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │  │ │
│  │  │  │ OPC-UA      │ │ Health      │ │ Log         │ │ Anomaly     │    │  │ │
│  │  │  │ Gateway     │ │ Monitor     │ │ Forwarder   │ │ Detection   │    │  │ │
│  │  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘    │  │ │
│  │  │  ┌─────────────┐                                                    │  │ │
│  │  │  │ Test Data   │  Azure Arc Agent                                   │  │ │
│  │  │  │ Collector   │  (Cloud Connectivity)                              │  │ │
│  │  │  └─────────────┘                                                    │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 5.2 Key Architectural Decisions

1. **All connections are outbound** - No firewall rules required at customer sites
2. **Workload Identity Federation** - Zero stored secrets in the platform
3. **GitOps deployment** - Git is the source of truth for all configuration
4. **Containerized workloads** - Traditional apps (HMI, OPC servers) run natively; value-add services run in K8s

## 5.3 Component Descriptions

### Azure Components

| Component | Purpose | Why It's Needed |
|-----------|---------|-----------------|
| **Azure DevOps** | CI/CD pipelines, Git repos, artifact storage | Automates image builds, stores infrastructure-as-code |
| **Azure Arc** | Hybrid management plane | Single pane of glass for all IPCs regardless of location |
| **Azure Container Registry** | Container image storage | Secure, private registry for edge workload images |
| **Azure Monitor / Log Analytics** | Centralized logging and dashboards | Visibility across all deployed panels |
| **Azure IoT Hub** | Telemetry ingestion | Receives data from OPC-UA gateway and data collectors |

### IPC Components

| Component | Purpose | Why It's Needed |
|-----------|---------|-----------------|
| **Windows 10 IoT Enterprise LTSC** | Base operating system | 10-year support, minimal bloat, enterprise features |
| **CIS Benchmark Hardening** | Security baseline | CMMC/NIST compliance foundation |
| **Traditional Applications** | HMI, OPC servers, test apps | Customer's core automation (not containerized) |
| **AKS Edge Essentials** | Lightweight Kubernetes | Runs containerized value-add services |
| **Azure Arc Agent** | Cloud connectivity | Enables remote management without VPN |

### Containerized Workloads

The PoC includes two categories of containerized workloads:

#### Production Workloads (Ship to Customers)

These are the **revenue-generating services** designed for customer deployment:

| Workload | Purpose | Data Flow |
|----------|---------|-----------|
| **OPC-UA Gateway** | Protocol translation | OPC-UA → MQTT → Azure IoT Hub |
| **Test Data Collector** | Results upload | File/DB → Azure Blob/IoT Hub |
| **Health Monitor** | System telemetry | Windows perf counters → Azure Monitor |
| **Log Forwarder** | Audit compliance | Windows Event Logs → Log Analytics |
| **Anomaly Detection** | Edge ML inference | Sensor data → Local model → Alerts |

#### PoC Simulators (Demo Only — Not for Production)

These workloads **generate realistic industrial data** to demonstrate platform capabilities. In production, they would be replaced by actual equipment (PLCs, test systems, vision cameras):

| Simulator | Simulates | Data Pattern | Business Line |
|-----------|-----------|--------------|-------------------|
| **OPC-UA Simulator** | Generic PLC | Time-series tags | General automation |
| **EV Battery Simulator** | Battery pack tester (96 cells) | High-speed, high-cardinality | Battery Test Systems |
| **Vision Simulator** | Machine vision inspection | Event-based (PASS/FAIL) | Machine Vision Systems |
| **Motion Simulator** | 3-axis servo gantry (OPC-UA) | Real-time state | Robotics & Motion Control |
| **Motion Gateway** | Motion OPC-UA to IoT Hub bridge | Time-series | (Supports Motion Simulator) |

> **Why multiple simulators?** Our customers generate diverse data patterns. Battery testers produce thousands of metrics per second. Vision systems produce discrete events. Motion systems require correlated real-time state. The simulators prove the platform handles **all** of these patterns—not just generic OPC-UA.

## 5.4 Network Architecture

**Critical Design Principle: All connections are OUTBOUND from the IPC.**

No inbound firewall rules are required at customer sites. The Arc agent and IoT Hub clients initiate outbound HTTPS connections to Azure endpoints.

```
IPC (Inside Customer Firewall)
    │
    ├──► Azure Arc Endpoints (HTTPS 443)
    │    ├── *.guestconfiguration.azure.com
    │    ├── *.his.arc.azure.com
    │    ├── *.dp.kubernetesconfiguration.azure.com
    │    └── management.azure.com
    │
    ├──► Azure IoT Hub (MQTT 8883 or AMQP 5671)
    │    └── {iothub-name}.azure-devices.net
    │
    ├──► Azure Container Registry (HTTPS 443)
    │    └── {acr-name}.azurecr.io
    │
    └──► Azure Monitor (HTTPS 443)
         └── *.ods.opinsights.azure.com
```

## 5.5 Security Architecture

| Layer | Control | NIST 800-171 Mapping |
|-------|---------|---------------------|
| Identity | Workload Identity Federation (no secrets) | 3.5.1, 3.5.2 |
| Network | Outbound-only, TLS 1.2+ | 3.13.8, 3.13.15 |
| Host | CIS Benchmark Level 1 hardening | 3.4.1, 3.4.2, 3.4.6 |
| Authentication | NTLMv2 only, 14-char passwords | 3.5.7, 3.5.8 |
| Audit | Comprehensive event logging | 3.3.1, 3.3.2 |
| Encryption | BitLocker (recommended), TLS in transit | 3.13.8, 3.13.16 |

---



---

# 8. Repository Structure

All implementation code lives in the Azure DevOps repository, cloned locally to:

```
C:\Projects\IPC-Platform-Engineering\
├── docker/                         # Dockerfiles and Python source
│   ├── opcua-gateway/              # [Production] OPC-UA to IoT Hub
│   ├── health-monitor/             # [Production] System health metrics
│   ├── log-forwarder/              # [Production] Security event logs
│   ├── anomaly-detection/          # [Production] Edge ML alerting
│   ├── test-data-collector/        # [Production] Test results upload
│   ├── opcua-simulator/            # [Simulator] Generic PLC
│   ├── ev-battery-simulator/       # [Simulator] 96-cell battery pack
│   ├── vision-simulator/           # [Simulator] Quality inspection
│   ├── motion-simulator/           # [Simulator] 3-axis gantry OPC-UA
│   └── motion-gateway/             # [Simulator] Motion OPC-UA bridge
├── kubernetes/                     # K8s manifests (GitOps source)
│   └── workloads/
│       ├── kustomization.yaml
│       ├── namespace.yaml
│       └── [workload folders]/
├── packer/                         # Golden image definition
│   └── windows-iot-enterprise/
├── pipelines/                      # Azure DevOps pipeline YAML
├── compliance/                     # CIS scripts, NIST mapping
└── docs/                           # This guide and supporting docs
```

---

# 9. Key Azure Resources

| Resource | Name | Resource Group |
|----------|------|----------------|
| Subscription | Azure subscription 1 | — |
| Container Registry | `acripcplatform1487` | rg-ipc-platform-acr |
| IoT Hub | `iothub-ipc-platform-5272` | rg-ipc-platform-monitoring |
| Log Analytics | `law-ipc-platform` | rg-ipc-platform-monitoring |
| Blob Storage | `stipcplatformXXXX` | rg-ipc-platform-monitoring |
| Arc Cluster | `aks-edge-ipc-factory-01` | rg-ipc-platform-arc |

**Full resource details in [01-Azure-Foundation.md](01-Azure-Foundation.md).**

---

*End of Overview Section*

**Next:** [01-Azure-Foundation.md](01-Azure-Foundation.md)
