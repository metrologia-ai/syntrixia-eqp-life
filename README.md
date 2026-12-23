# Syntrixia® EqpLife Ontology™

**Document:** README.md

**Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.**

**Created:** 2026-11-28

## 0. Solution Overview

Syntrixia® EqpLife Ontology™ is the semiconductor equipment knowledge graph of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own plant. It is a formal, machine-checkable description of what each piece of equipment is across its lifecycle: the equipment, its chambers, components and parts, the catalog of sensors attached at any of those levels, the operating states the equipment moves through, and the recipes, process steps and dependencies around it. Its modeling target is equipment effectiveness: it carries every state, time bucket and unit count needed to compute overall equipment effectiveness (OEE), availability, mean time between failures and mean time to repair on the published semiconductor equipment standards, and it lets a fault or a change be traced through the equipment hierarchy and along process dependencies. One model is authored once, checked and released through a gate, then served as a low-latency graph that grounds the AI agents of DataFabrica™ AI in facts instead of guesses. It is bundled as seven functional domains, each a group of services addressed by a domain-style name such as `graph.<domain>`, all running on a Kubernetes cluster at your site.

## 1. EqpLife Ontology™ Architecture

```text
 Industry standards, vendor equipment models, process engineering knowledge
                      |
 +--------------------v----------------------------------------------------+
 | Your site: a cluster on hardware your organization owns                 |
 |  define.<domain>   ontology editing, standards reuse, vocabulary,       |
 |                    vendor extensions                                    |
 |        | full model, versioned                                          |
 |  govern.<domain>   system of record, consistency reasoning,             |
 |                    validation, release gate                             |
 |        | released model only                                            |
 |  graph.<domain>    the running equipment knowledge graph:               |
 |                    equipment model, sensor catalog, states and events   |
 |        |                                                                |
 |  reason.<domain>   effectiveness metrics, hierarchy and dependency      |
 |                    traversal, agent query tools                         |
 |  sync.<domain>     fleet facts, lakehouse join, writeback (to graph)    |
 |  access.<domain>   identity (OIDC), secrets, certificates, audit        |
 |  observe.<domain>  metrics, logs, alerts, dashboards                    |
 +--------------------+----------------------------------------------------+
                      v
 Grounded context for AI agents, equipment effectiveness metrics, fault and impact traces
```

- Control flow: standards and equipment knowledge enter at the top and leave as grounded facts, metrics and traces at the bottom.
- Subject: the model describes the equipment asset, not its telemetry; sensor readings are data correlated to the asset.
- Define: one model is written once, reusing published industry standards instead of reinventing them.
- Govern: the full model is the system of record; only a version that passes the consistency and validation gate is released.
- Graph: the released model runs as a typed graph holding the equipment hierarchy, the sensor catalog and discrete, decision-relevant events.
- Reason: metrics are defined once in the graph and never re-implemented by a consumer.
- Sync: loads equipment facts, joins bulk sensor history that stays in the lakehouse, and records agent decisions.
- Shared services: access and observe serve every domain.
- Deployment: everything inside the frame runs at your site.

## 2. EqpLife Ontology™ Components

| Domain             | Capability                      | Service names                                                 |
| :----------------- | :------------------------------ | :------------------------------------------------------------ |
| `define.<domain>`  | Write the model once            | editor.define, standards.define, vocab.define, vendors.define |
| `govern.<domain>`  | Check and release               | record.govern, infer.govern, shapes.govern, release.govern    |
| `graph.<domain>`   | Hold the running graph          | model.graph, sensors.graph, states.graph, process.graph       |
| `reason.<domain>`  | Answer questions over the graph | metrics.reason, trace.reason, depends.reason, tools.reason    |
| `sync.<domain>`    | Keep facts current              | register.sync, events.sync, join.sync, writeback.sync         |
| `access.<domain>`  | Identity, secrets, certificates | idp.access, secrets.access, certs.access, audit.access        |
| `observe.<domain>` | Watch the knowledge plane       | metrics.observe, logs.observe, alerts.observe, dash.observe   |

- Cards: each row is one domain.
- Rows: the capability on the left, the service name it is addressed by on the right.
- Naming: read as `service.domain.<domain>`, for example `model.graph.<domain>`.
- Equipment model: four levels, equipment, chamber, component and part; the chamber level is what sets process equipment apart from other assets.
- Sensor catalog: a catalog, not a tree level; a sensor attaches to any of the four levels.
- Process context: recipes and their parameters, process steps, lots and the directional dependencies between them.
- Vendor extensions: add a vendor's equipment types on top of the shared model without changing it.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 3. Integration Architecture

```text
  Configuration sources            Controlled rollout               Running knowledge plane
 +--------------------------+     +---------------------------+    +------------------------------+
 | Site deployment values   |--+  | Versioned configuration   |    | One namespace; access and    |
 | domain name, storage     |  +->| repository, reviewed      |    | observe shared:              |
 | class, replicas,         |  |  | changes                   |    |  define   govern   graph     |
 | capacity                 |  |  +-------------+-------------+    |  reason   sync     access    |
 +--------------------------+  |                v                  |  observe                     |
 | Tenant definitions       |--+  +---------------------------+    |                              |
 | tenant id, sites,        |  |  | Validation                |    | Per-tenant isolation:        |
 | regions, quotas          |  |  | consistency check, shape  |    |  tenant id on entities,      |
 +--------------------------+  |  | check, dry run            |    |  facts and decisions         |
 | Ontology definitions     |--+  +-------------+-------------+    |                              |
 | standards versions, model|                   v                  | Applied by model release:    |
 | modules, vocabulary,     |     +---------------------------+    |  model, metric definitions,  |
 | validation shapes        |     | Scripted rollout          |--->|  vocabulary                  |
 +--------------------------+     | versioned manifests,      |    |                              |
 | Secrets                  |     | service by service        |    | Applied by rolling update:   |
 | credentials and          |     +---------------------------+    |  services, capacity,         |
 | certificates, held in the|------- secret references only ------>|  replicas                    |
 | secrets manager          |                                      |                              |
 +--------------------------+                                      +------------------------------+

  Deployment profiles (same configuration model at every size)
 +------------------------------+    +------------------------------+    +------------------------------+
 | Pilot                        |--->| Production                   |--->| Multi-site                   |
 | single site, one equipment   |    | full fleet, scheduled        |    | one cluster per region, one  |
 | family                       |    | validation runs              |    | shared core model            |
 +------------------------------+    +------------------------------+    +------------------------------+
```

- Source: site values, tenant definitions and ontology definitions are kept in a versioned repository.
- Standards: each reused standard is pinned to a version, so a release is reproducible.
- Rollout: changes are validated, then rolled out from versioned manifests one service at a time.
- Namespace: the define, govern, graph, reason and sync services run in one knowledge plane namespace; access and observe are platform services shared with the rest of the suite.
- Secrets: credentials and certificates stay in the secrets manager and are only referenced.
- Multitenancy: the tenant identifier is carried on entities, facts and written decisions, and is the key that scopes queries.
- Multi-region: the Multi-site profile runs one cluster per region around one shared core model; a tenant definition lists its sites and regions.
- Model changes: the model, its metric definitions and its vocabulary reach the running graph only through a release.
- Core and vault: durable equipment and process semantics belong in the model; proprietary recipe values and site-specific heuristics stay in your operational data.
- Profiles: the reference deployment runs the Pilot profile, one instance of each service on one node with node-local storage.
- Sizing: workload dependent; Metrologia can advise.

## 4. License Information

<!-- BEGIN COMMON LICENSE SECTION -->

This Syntrixia® product is available under the free Metrologia License to Use. In short (the license text controls):

- Eligibility: 100 to 3000 employees, counted together with all affiliates.
- On-premises only: run it on hardware you own and control at your own sites; no public cloud or third-party hosting.
- Internal use only: no resale, sublicensing, hosting for others or providing it as a service.
- No disclosure: no code or other artifact may be shown to anyone without Metrologia's prior written consent.
- Modifications: you may modify it for your own use and must share your modifications with Metrologia.
- Everything else: the general license governs all other use, including consulting and support.

Full terms and how to apply:

- [METROLOGIA-FREE-LICENSE.md](licenses/METROLOGIA-FREE-LICENSE.md)
- [METROLOGIA-LICENSE.md](licenses/METROLOGIA-LICENSE.md)
- [LICENSE-REQUEST.md](licenses/LICENSE-REQUEST.md)
- [Apply for the FREE License to Use](https://www.metrologia.io/apply_license.html)
- [Contact sales](https://www.metrologia.io/contact_sale.html)

<!-- END COMMON LICENSE SECTION -->
