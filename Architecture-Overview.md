```mermaid
flowchart TD

subgraph group_frontend["Student interface"]
  node_app["Page navigation<br/>[App.jsx]"]
  node_api_client["API client<br/>[api.js]"]
  node_dashboard["Campus dashboard<br/>[Dashboard.jsx]"]
  node_login["Login and signup<br/>[Login.jsx]"]
  node_signup["Signup form<br/>[SignUp.jsx]"]
  node_profile["Student profile<br/>[Profile.jsx]"]
  node_interests["Interest options<br/>[interests.js]"]
  node_reviews["Professor reviews<br/>[Reviews.jsx]"]
  node_professor_page["Professor details<br/>[ProfessorPage.jsx]"]
  node_navbar["Navigation bar<br/>[NavBar.jsx]"]
end

subgraph group_backend["API and domain services"]
  node_backend_api["REST API and routing<br/>[main.py]"]
  node_recommendations["Event recommendations"]
  node_interest_service["Interest matching"]
end

subgraph group_storage["Campus data"]
  node_db_access["Campus data access<br/>[database.py]"]
  node_postgres[("PostgreSQL")]
end

subgraph group_rag["Chat and campus knowledge"]
  node_rag_pipeline["Chat answer pipeline<br/>[pipeline.py]"]
  node_retrieval["Semantic retrieval<br/>[retriever.py]"]
  node_rag_config["RAG configuration<br/>[config.py]"]
  node_ollama["Ollama inference"]
  node_prompting["Answer prompts<br/>[prompt.py]"]
end

subgraph group_collection["Knowledge collection"]
  node_scrapers["Campus web scrapers"]
  node_ingestion["Document ingestion<br/>[ingest.py]"]
  node_chunking["Document chunking<br/>[chunker.py]"]
end

node_student(("Student"))

node_student -->|"uses"| node_app
node_app -->|"routes to"| node_dashboard
node_app -->|"routes to"| node_login
node_app -->|"routes to"| node_signup
node_app -->|"routes to"| node_profile
node_app -->|"routes to"| node_reviews
node_app -->|"routes to"| node_professor_page
node_dashboard -->|"requests data"| node_api_client
node_login -->|"authenticates via"| node_api_client
node_signup -->|"creates account via"| node_api_client
node_profile -->|"reads interests"| node_api_client
node_profile -->|"uses choices"| node_interests
node_signup -->|"uses choices"| node_interests
node_reviews -->|"loads reviews"| node_api_client
node_reviews -->|"opens professor"| node_app
node_professor_page -->|"reads and updates"| node_api_client
node_navbar -->|"reads user"| node_api_client
node_api_client -->|"sends HTTP requests"| node_backend_api
node_backend_api -->|"calls data access"| node_db_access
node_db_access -->|"reads and writes"| node_postgres
node_backend_api -->|"requests event matches"| node_recommendations
node_backend_api -.->|"may invoke chat"| node_rag_pipeline
node_backend_api -.->|"may use interest matching"| node_interest_service
node_rag_pipeline -->|"embeds and searches"| node_retrieval
node_rag_pipeline -->|"sends generation request"| node_ollama
node_rag_pipeline -->|"loads settings"| node_rag_config
node_retrieval -->|"loads model settings"| node_rag_config
node_scrapers -.->|"may provide source content"| node_ingestion
node_ingestion -.->|"may prepare chunks"| node_chunking
node_rag_pipeline -.->|"may compose prompt"| node_prompting

click node_app "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/App.jsx"
click node_api_client "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/api.js"
click node_dashboard "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/pages/Dashboard.jsx"
click node_login "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/pages/Login.jsx"
click node_signup "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/pages/SignUp.jsx"
click node_profile "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/pages/Profile.jsx"
click node_interests "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/interests.js"
click node_reviews "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/pages/Reviews.jsx"
click node_professor_page "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/pages/ProfessorPage.jsx"
click node_navbar "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/frontend/src/components/NavBar.jsx"
click node_backend_api "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/main.py"
click node_recommendations "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/event_recommender.py"
click node_interest_service "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/recommendation_service.py"
click node_db_access "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/database.py"
click node_rag_pipeline "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/rag/pipeline.py"
click node_retrieval "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/rag/retriever.py"
click node_rag_config "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/rag/config.py"
click node_scrapers "https://github.com/calculusrabbit/smart_campus_assistant/tree/main/services/rag/scrapers"
click node_ingestion "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/rag/processing/ingest.py"
click node_chunking "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/rag/processing/chunker.py"
click node_prompting "https://github.com/calculusrabbit/smart_campus_assistant/blob/main/services/rag/processing/prompt.py"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_app,node_api_client,node_dashboard,node_login,node_signup,node_profile,node_interests,node_reviews,node_professor_page,node_navbar toneBlue
class node_backend_api,node_recommendations,node_interest_service toneAmber
class node_db_access,node_postgres toneMint
class node_rag_pipeline,node_retrieval,node_rag_config,node_ollama,node_prompting toneRose
class node_scrapers,node_ingestion,node_chunking,node_student toneIndigo
```