# test_mermaid
flowchart LR

%% ================= PRIMARY =================
subgraph PRIMARY["Primary Region: me-central1 (ACTIVE)"]

USER[Users]

APP1[Cloud Run: tatbiq-app-primary]
FS1[Firestore: (default)]
B1[Prod Buckets 1-5]
EB1[Firestore Export Bucket\n tatbiq-firestore-export-primary]

USER --> APP1
APP1 --> FS1
APP1 --> B1

%% Export Flow
FS1 -->|Scheduled Export| EB1

end

%% ================= DR =================
subgraph DR["DR Region: asia-south1 (PASSIVE → ACTIVE DURING FAILOVER)"]

APP2[Cloud Run: tatbiq-app-dr\n(Deployed during DR)]
FS2[Firestore: dr-db]
DB1[DR Buckets 1-5]
EB2[DR Export Bucket\n tatbiq-firestore-export-dr]

APP2 --> FS2
APP2 --> DB1

end

%% ================= DATA REPLICATION =================

%% Bucket replication
B1 -->|Replication / Transfer Job| DB1

%% Export replication
EB1 -->|Copy / Replication| EB2

%% Import flow
EB2 -->|Import during DR| FS2
