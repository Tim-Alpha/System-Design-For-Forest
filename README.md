# System-Design-For-Forest
```mermaid
flowchart LR

  %% Host App
  subgraph Host["Host App (React Native - Bare)"]
    HWebView["WebView Runtime"]
    HBridge["Host Bridge (Native)"]
    HPolicy["Policy Engine (On-device)"]
    HLogger["Audit Logger → Backend"]
  end

  %% Backend
  subgraph Backend["Backend (Node.js)"]
    BAPI["Asset & Bundle API"]
    BSigner["Bundle Signer / Validator"]
    BStorage["Asset Storage (CDN)"]
    BAccount["Revenue & Accounting"]
    BAdmin["Admin Console"]
  end

  %% Mini Apps
  subgraph MiniApps["Mini-Apps (React.js Bundles)"]
    M1["Movie Mini-App (bundle.js + manifest.json)"]
    M2["Todo Mini-App (bundle.js + manifest.json)"]
  end

  %% Connections
  Host -->|Fetch bundle link| BAPI
  Host -->|Upload audit logs| BAPI

  HWebView <--> HBridge
  HBridge <--> HPolicy
  HPolicy --> HLogger

  M1 -->|Asset URLs only| BStorage
  M2 -->|Asset URLs only| BStorage

  BSigner -->|Sign bundle| BStorage

  BAdmin -->|Disable app / revoke| BAPI --> Host

  Host -->|Revenue events| BAccount

```
