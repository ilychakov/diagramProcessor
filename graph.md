```mermaid
%% -------------------------------------------------------------------------
%% System A — Checkout Flow
%% diagram_id : checkout-flow-01
%% generated  : 2026-08-21T04:53:48+00:00 by tools/generate_graph.py (renderer: template)
%% parameters : level=high date=live profile=tiered-lr rankdir=LR
%% nodes      : 8 visible / 6 collapsed
%% edges      : 7 visible / 4 dropped
%% DO NOT EDIT BY HAND — regenerate with tools/generate_graph.py
%% -------------------------------------------------------------------------
graph LR

  subgraph client["Client"]
    direction LR
    storefront-web("Storefront Web App<br/>99.9%"):::client
  end

  subgraph edge["Edge"]
    direction LR
    api-gateway{{"Public API Gateway<br/>99.95%"}}:::gateway
  end

  subgraph application["Application"]
    direction LR
    auth-service("Authentication &amp;<br/>Authorization Engine<br/>🔒 99.95%"):::microservice
    billing-engine("Core Billing Engine<br/>✓"):::microservice
    checkout-service("Checkout API Service<br/>✓ 99.9%"):::microservice
    order-management-system["Order Management System"]:::domain
    payment-processing-system["Payment Processing<br/>Domain"]:::domain
  end

  subgraph external["External"]
    direction LR
    stripe-api(["Stripe (external)<br/>💳"]):::external
  end

  %% --- relationships ---
  api-gateway ==>|"Validate JWT (grpc)"| auth-service
  api-gateway ==>|"Create order (rest)"| checkout-service
  billing-engine ==>|"Dispatch charge (grpc)"| payment-processing-system
  checkout-service ==>|"Price &amp; tax (grpc)"| billing-engine
  checkout-service -.->|"order.created (kafka)"| order-management-system
  payment-processing-system ==>|"Card authorization (https)"| stripe-api
  storefront-web ==>|"Browse &amp; checkout (https)"| api-gateway

  %% --- component type styles (general/design_system.json) ---
  classDef client fill:#4C51BF,stroke:#3C366B,stroke-width:3px,color:#FFFFFF
  classDef domain fill:#EDF2F7,stroke:#4A5568,stroke-width:3px,color:#1A202C
  classDef external fill:#718096,stroke:#2D3748,stroke-width:3px,color:#FFFFFF
  classDef gateway fill:#2C7A7B,stroke:#234E52,stroke-width:3px,color:#FFFFFF
  classDef microservice fill:#2B6CB0,stroke:#2A4365,stroke-width:3px,color:#FFFFFF

  %% --- edge styles ---
  linkStyle 0 stroke:#C53030,stroke-width:3px
  linkStyle 1 stroke:#C53030,stroke-width:3px
  linkStyle 2 stroke:#C53030,stroke-width:3px
  linkStyle 3 stroke:#C53030,stroke-width:3px
  linkStyle 4 stroke:#B7791F,stroke-width:1px
  linkStyle 5 stroke:#C53030,stroke-width:3px
  linkStyle 6 stroke:#C53030,stroke-width:3px

%% --- resolved tags (machine readable, consumed by tools/miro_sync.py) ---
%% tags: api-gateway {"availability_slo": "99.95%", "component_type": "gateway", "criticality": "tier-1", "data_classification": "internal", "domain": "platform", "environment": "prod", "lifecycle_state": "live", "owner_team": "Platform Infrastructure", "tier": "edge"}
%% tags: auth-service {"availability_slo": "99.95%", "compliance_scope": ["gdpr"], "component_type": "microservice", "criticality": "tier-1", "data_classification": "pii", "domain": "platform", "environment": "prod", "jira_key": "ARCH-102", "jira_status": "Done", "lifecycle_state": "live", "owner_team": "Security", "tier": "application"}
%% tags: billing-engine {"compliance_scope": ["sox"], "component_type": "microservice", "criticality": "tier-1", "data_classification": "internal", "domain": "payments", "environment": "prod", "jira_key": "ARCH-103", "jira_status": "Done", "lifecycle_state": "live", "owner_team": "Payments", "tier": "application"}
%% tags: checkout-service {"availability_slo": "99.9%", "component_type": "microservice", "criticality": "tier-1", "data_classification": "internal", "domain": "order-management", "environment": "prod", "jira_key": "ARCH-101", "jira_status": "Done", "lifecycle_state": "live", "owner_team": "Commerce Platform", "tier": "application"}
%% tags: order-management-system {"component_type": "domain", "criticality": "tier-1", "data_classification": "internal", "domain": "order-management", "environment": "prod", "lifecycle_state": "live", "owner_team": "Commerce Platform", "tier": "application"}
%% tags: payment-processing-system {"compliance_scope": ["pci-dss", "sox"], "component_type": "domain", "criticality": "tier-1", "data_classification": "internal", "domain": "payments", "environment": "prod", "lifecycle_state": "live", "owner_team": "Payments", "tier": "application"}
%% tags: storefront-web {"availability_slo": "99.9%", "component_type": "client", "criticality": "tier-1", "data_classification": "internal", "domain": "order-management", "environment": "prod", "lifecycle_state": "live", "owner_team": "Web Experience", "tier": "client"}
%% tags: stripe-api {"compliance_scope": ["pci-dss"], "component_type": "external", "criticality": "tier-1", "data_classification": "pci", "domain": "payments", "environment": "prod", "lifecycle_state": "live", "owner_team": "Payments", "tier": "external"}
```
