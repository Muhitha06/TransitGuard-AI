## TransitGuard AI
### AI-Powered, IoT-Enabled and Blockchain-Integrated Freight Intelligence Platform

> An IoT-enabled AI and blockchain platform detecting suspicious freight patterns through explainable intelligence and enabling secure, tamper-evident agency collaboration.

---

## 1. Problem Statement

Narcotics trafficking through freight networks is difficult to identify because warning signs are scattered across transportation routes, cargo records, vehicle movements and multiple organisations.

Customs, police, port authorities and narcotics-control units often operate with fragmented information, making intelligence sharing and verification challenging.

Route monitoring alone cannot identify every suspicious activity, especially when consignments follow normal transportation routes.

TransitGuard AI addresses this challenge through multi-dimensional analysis of transportation patterns, cargo documentation, sensor readings and relationships between vehicles and consignments.

It uses AI to identify inconsistencies and generate explainable alerts for authorised analysts. IoT devices provide transportation data, while blockchain maintains tamper-evident records and enables permission-based intelligence sharing.

**Human verification remains essential for every alert.**

---

## 2. Proposed Solution

TransitGuard AI is an IoT-enabled intelligence platform combining machine learning, graph analytics and multi-dimensional anomaly detection to identify suspicious freight patterns.

The platform integrates:

- AI-based anomaly detection.
- IoT-based transportation monitoring.
- Graph analytics for identifying suspicious relationships.
- Explainable AI for understanding detected anomalies.
- Blockchain-based verification of alert integrity.
- Smart contracts for permission-controlled information sharing.
- A central dashboard for monitoring and reviewing alerts.

---

## 3. Key Features

### AI-Based Anomaly Detection
- Detects unusual freight transportation patterns.
- Identifies inconsistencies in cargo documentation.
- Analyses sensor readings and vehicle movement.
- Uses Isolation Forest for anomaly detection.
- Generates alerts with explanations.

### IoT-Based Monitoring
- Collects transportation-related sensor information.
- Supports GPS-based vehicle tracking.
- Uses ESP32 for hardware integration.
- Monitors movement and environmental conditions.
- Supports simulated transportation data when hardware is unavailable.

### Graph Analytics
- Analyses relationships between vehicles, consignments and routes.
- Identifies unusual connections and repeated patterns.
- Uses NetworkX for graph-based analysis.

### Blockchain Security
- Maintains tamper-evident alert records.
- Uses SHA-256 hashing for integrity verification.
- Uses Solidity smart contracts.
- Supports role-based access permissions.
- Maintains auditable access-event records.

### Explainable AI
- Explains why an alert was generated.
- Identifies contributing anomaly features.
- Uses SHAP-based feature contribution analysis.
- Helps analysts understand alerts before taking action.

---

## 4. System Architecture

```text
       IoT Devices / Simulated Truck Data
                     |
                     v
          Data Collection Module
                     |
                     v
          Data Processing Pipeline
                     |
          -------------------------
          |                       |
          v                       v
   AI Anomaly Detection     Graph Analytics
          |                       |
          ----------- ------------
                     |
                     v
           Explainable AI Engine
                     |
                     v
             Alert Generation
                     |
                     v
           SHA-256 / HMAC-SHA256
                     |
                     v
          Solidity Smart Contracts
                     |
                     v
             Blockchain Ledger
                     |
                     v
          Authorised Agency Access
                     |
                     v
             Web Dashboard
                     |
                     v
              Human Review
```

---

## 5. Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Anomaly Detection | Isolation Forest |
| Explainable AI | SHAP |
| Graph Analytics | NetworkX |
| Data Processing | Pandas, NumPy |
| IoT Hardware | ESP32, GPS, MPU6050 (Optional) |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Map Integration | Leaflet, OpenStreetMap |
| Smart Contracts | Solidity |
| Blockchain Development | Hardhat |
| Blockchain Integration | Web3.py |
| Blockchain Network | Local Hardhat Network, Ethereum Sepolia |
| Cryptographic Hashing | SHA-256 / HMAC-SHA256 |
| Development Tools | VS Code, Git, GitHub |

---

## 6. AI and Explainability

TransitGuard AI uses machine learning and graph analytics to identify unusual patterns in freight transportation.

### Isolation Forest
Used to detect abnormal patterns in transportation data.

### Rule-Based Validation
Checks inconsistencies such as:
- Declared cargo weight versus measured weight.
- Unusual vehicle stops.
- Unexpected sensor readings.
- Inconsistent transportation records.

### Graph Analytics
Uses NetworkX to analyse relationships between vehicles, routes and consignments.

### Explainable AI
Uses SHAP-based feature contribution analysis to help explain which features contributed to an anomaly alert.

### Model Evaluation
The model will be evaluated using:
- Precision
- Recall
- F1-score

Synthetic datasets with injected anomalies will be used during development and testing.

**Important:** An anomaly alert is only an indication for further review. It does not establish criminal activity or prove the presence of narcotics. Physical inspection and authorised investigation remain necessary.

---

## 7. Blockchain Architecture

Blockchain provides a shared, tamper-evident verification mechanism for participating organisations.

### Why Blockchain?

A conventional database controlled by one organisation creates challenges in independently verifying records and maintaining shared accountability.

Blockchain helps address these challenges through:
- Tamper-evident records.
- Independent integrity verification.
- Smart-contract-based access management.
- Auditable access history.
- Reduced dependence on a single organisation.

### Smart Contract Functionality

The Solidity smart contracts are designed to support:

1. Alert registration.
2. Alert hash verification.
3. Role-based agency access.
4. Time-limited access permissions.
5. Permission revocation.
6. Access-event logging.

### Implemented Smart Contract

The initial `AlertRegistry.sol` smart contract has been developed using Solidity and successfully compiled with Hardhat.

It currently supports:
- Alert registration using unique alert IDs.
- SHA-256 hash-based integrity verification.
- Retrieval of registered alert metadata.
- Owner-restricted alert registration.

Additional features, including role-based agency permissions, access revocation and access-event logging, are planned for future development.

### On-Chain Data

Only limited, non-identifying information will be stored on-chain:

- Non-identifying alert ID.
- Cryptographic alert hash.
- Blockchain timestamp.
- Agency role identifier.
- Access-event records such as grant, revoke and verify.

### Off-Chain Data

Sensitive information will remain encrypted off-chain:

- Vehicle identification details.
- GPS coordinates and routes.
- Cargo information and documents.
- Personal identities.
- Investigation records.

### Hash Protection

Alert integrity is protected using SHA-256 hashing with a secret salt, or HMAC-SHA256. The salt or secret key is securely retained off-chain by the issuing agency to reduce the risk of guessing predictable alert records.

### Blockchain Network

- Local Hardhat network for development and testing.
- Ethereum Sepolia testnet for the demonstration.
- A permissioned Ethereum-compatible network is considered for potential production deployment.

**Demo Privacy:** The prototype uses the public Ethereum Sepolia testnet with synthetic data and test accounts only. No real transportation records, personal information or sensitive agency data are stored on the public blockchain.

---

## 8. IoT and Hardware Integration

The hardware module is designed to represent a transportation monitoring device installed inside a freight vehicle.

### Proposed Hardware Components

| Component | Purpose |
|---|---|
| ESP32 (Optional) | Main microcontroller |
| GPS Module (Optional) | Vehicle location tracking |
| MPU6050 (Optional) | Movement and vibration monitoring |
| Temperature Sensor (Optional) | Environmental monitoring |
| Wi-Fi / GSM | Data communication |

The hardware module will collect transportation-related data and transmit it to the backend for analysis.

A simulated truck-tracking module will also be provided to demonstrate vehicle movement, route deviations and transportation anomalies without requiring physical hardware.

---

## 9. Web Application

The web application will provide a central interface for monitoring transportation activities and reviewing alerts.

### Planned Dashboard Modules

**1. Transportation Monitoring**
- Displays simulated truck locations.
- Shows transportation routes.
- Tracks vehicle movement over simulated time.

**2. Anomaly Detection**
- Displays detected irregularities.
- Identifies suspicious transportation patterns.
- Shows anomaly scores.

**3. Explainable Alerts**
- Displays reasons behind generated alerts.
- Highlights contributing features.
- Supports analyst review.

**4. Blockchain Verification**
- Displays alert verification status.
- Shows transaction references.
- Demonstrates hash integrity verification.

**5. Agency Access Management**
- Demonstrates authorised access.
- Supports permission management.
- Displays access-event history.

---

## 10. Public Goods Contribution

TransitGuard AI is designed to contribute reusable tools and resources to the transportation security and blockchain ecosystem.

Planned open-source contributions include:

- Reusable anomaly detection components.
- Synthetic transportation datasets.
- Graph analytics implementation.
- Solidity smart contracts.
- Blockchain verification mechanisms.
- Technical documentation.
- Reusable demonstration modules.

This project is licensed under the MIT License.

---

## 11. Privacy, Security and Ethical Considerations

TransitGuard AI follows a privacy-conscious approach.

- Uses synthetic data for development and demonstration.
- Keeps sensitive transportation information off-chain.
- Uses cryptographic hashing for integrity verification.
- Keeps secret salts and HMAC keys off-chain.
- Uses role-based access permissions.
- Maintains auditable access-event records.
- Avoids treating AI-generated alerts as proof of wrongdoing.
- Requires human review before any action is taken.
- Requires authorised physical inspection and investigation where appropriate.

The system is intended to support transportation intelligence and responsible information sharing, not replace human judgement.

---

## 12. Business Model and Potential Users

### Potential Users

- Customs departments.
- Narcotics-control units.
- Police departments.
- Port authorities.
- Freight forwarding companies.
- Courier and logistics organisations.

### Revenue Model

- Institutional pilot licences.
- Annual agency subscriptions.
- Per-seat subscription plans.
- Logistics compliance subscriptions.
- Integration and deployment services.

The initial deployment could focus on one freight corridor or port through collaboration with an authorised agency and a logistics operator.

No institutional partnership is claimed at the prototype stage.

---

## 13. Development Roadmap

| Phase | Timeline | Planned Activities |
|---|---|---|
| Phase 1 | Dec 13–15 | Project foundation, documentation, synthetic dataset and Hardhat setup |
| Phase 2 | Dec 16–22 | AI anomaly detection, graph analytics and smart contract development |
| Phase 3 | Dec 23–29 | Truck simulation, backend and dashboard development |
| Phase 4 | Dec 30–Jan 4 | Blockchain integration, permissions and Web3.py integration |
| Phase 5 | Jan 5–8 | System integration, testing, debugging and final demonstration preparation |

**Note:** This roadmap represents planned development activities, not completed implementation. Hardware integration is optional; the software-based simulation will serve as the guaranteed demonstration path.

---

## 14. Repository Structure

TransitGuard-AI/
│
├── hardware/
│   ├── esp32/
│   ├── gps_tracking/
│   └── sensor_monitoring/
│
├── ai_engine/
│
blockchain/
│
├── contracts/
│   └── AlertRegistry.sol
│
├── deployment/
│
├── test/
│   └── AlertRegistry.ts
│
├── artifacts/
├── cache/
├── hardhat.config.ts
├── package.json
└── README.md
│
├── backend/
│
├── frontend/
│   └── assets/
│
├── datasets/
│
├── docs/
│   └── diagrams/
│
├── tests/
│
├── README.md
├── LICENSE
└── .gitignore


---

## 15. Team

**Project Name:** TransitGuard AI  
**Track:** Public Goods  
**Team Size:** 5 Members

| Member | Role |

| Muhitha K | Team Lead – Frontend & UI Developer |
| Mohanalakshmi S | Blockchain Developer |
| Hariram S | 	|IoT & Hardware Engineer |
| Praveen Kumar B | AI & System Integration |
| Soundariya M | Backend & Database Developer |

---

## 16. Current Development Status

| Component | Status |
|---|---|
| Project Concept | Defined |
| Problem Statement | Defined |
| System Architecture | Designed |
| GitHub Repository | Created |
| Hardhat Setup | Completed |
| AlertRegistry.sol | Developed and compiled |
| Smart Contract Testing | Pending |
| AI Anomaly Detection | Planned |
| Graph Analytics | Planned |
| IoT Integration | Planned |
| Blockchain Integration | Pending |
| Web Dashboard | Planned |
| Hardware Prototype | Optional / Planned ||

---

## 17. License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

### TransitGuard AI

**Detect Patterns. Verify Intelligence. Strengthen Collaboration.**
