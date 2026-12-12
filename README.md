<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Semantic Knowledge Graph Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Semantic-Knowledge-Graph/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Semantic-Knowledge-Graph?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Semantic-Knowledge-Graph/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Semantic-Knowledge-Graph?style=flat-square&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Semantic-Knowledge-Graph/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Semantic-Knowledge-Graph?style=flat-square&color=brightgreen" alt="Last Commit" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Semantic-Knowledge-Graph/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🕸️ Awesome-Semantic-Knowledge-Graph

## 🧠 Top Semantic Knowledge Graph Ecosystem

✨ **Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on RDF/OWL Triple Stores, Property Graph Databases, GraphRAG & AI Knowledge Graphs, Virtual Knowledge Graphs, Ontology Editors & Graph Algorithms*  

📅 **Last updated: December 2026**

🌐 This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Semantic Knowledge Graphs**. These systems represent complex real-world entities, relationships, taxonomies, and OWL/RDFS ontologies as interconnected graphs—enabling SPARQL/Cypher/Gremlin reasoning, entity resolution, Virtual Knowledge Graph federation, and ontology-grounded GraphRAG for AI agents.

🏆 **Examples** include Palantir Semantic Graph, Neo4j Aura, Stardog, Ontotext GraphDB, Amazon Neptune, TigerGraph, TopBraid EDG, PoolParty, Diffbot, and Metaphor (the category leaders).

⚡ **Open-source emphasis**: This section is heavily expanded with every major active project for RDF/SPARQL triple stores, labeled property graph engines, LLM-powered GraphRAG construction frameworks, virtual SQL-to-graph mappers, and ontology modeling tools — ideal for knowledge graph architects, semantic web engineers, AI/GraphRAG developers, and data scientists.

🤝 Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [☁️ SaaS/Hosted Platforms](#-saashosted-platforms)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [ℹ️ Disclaimer](#-disclaimer)

## ☁️ SaaS/Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The Enterprise Knowledge Graph sector is estimated at **$2.9 billion in 2025** and **$3.5 billion in 2026** (Grand View Research, ~21.3% CAGR toward $13.4B by 2033; narrower core graph-platform estimates place 2026 spend around **$1.5B–$1.9B**), accelerated by enterprise GraphRAG and AI agent grounding. Rather than a winner-take-all market, the sector is **moderately concentrated at the top yet broadly fragmented**: hyperscalers and flagship graph leaders (AWS, Palantir, Neo4j) capture a substantial share of enterprise revenue, while the broader ecosystem remains split across specialized RDF/OWL semantic vendors, vertical taxonomy suites, and fast-growing open-source frameworks.

| 🚀 Platform | 📝 Description | 💰 Company Size (Revenue / Valuation) | 💵 Pricing (Starting Tier) | 🆓 Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| ☁️ **[Amazon Neptune](https://amazon.com)** | Managed graph database service supporting both Property Graph (openCypher, Gremlin) and W3C RDF (SPARQL) models with high availability and Neptune Analytics. | **~$128.7B** AWS revenue (2025; Amazon >$2T market cap) | Provisioned `db.r6g.large` from **$0.312/hr** (~$228/mo) or `db.r5.large` from **$0.348/hr** (~$254/mo); Serverless from **$0.1098/NCU-hr** + **$0.10/GB-mo** storage + **$0.20/1M** I/O. | **30-day free trial** for new accounts: up to **750 hrs** of `db.t3.medium` or `db.t4g.medium` usage, **10M I/O requests**, **1 GB DB storage**, and **1 GB backup storage**. |
| 🏛️ **[Palantir Foundry (Semantic Graph & Ontology)](https://palantir.com)** | Enterprise operational knowledge graph platform mapping structured and unstructured data into semantic objects, kinetic actions, and relationships to power applications and AI agents. | **~$420B–$445B** market cap / **$4.48B** revenue (2025) | AWS Marketplace Foundry Subscription Units from **$50,000–$100,000+**; narrow single-use enterprise contracts typically start around **$250,000/yr** (standard enterprise deals $500K–$2M/yr). | **Free-forever AIP / Foundry Developer Tier ($0):** sandboxed learning environment with strict platform-baked compute and storage caps (no overage charges; non-production use only). |
| 🔗 **[Neo4j Aura (AuraDB & AuraDS)](https://neo4j.com)** | Fully managed cloud property graph database and data science platform built for enterprise knowledge graphs, fraud networks, recommendations, and GraphRAG workloads. | **$2B+** valuation / **$200M+** ARR | AuraDB Professional starts at **$0.09/GB-RAM/hr** (~**$65/mo** for a 1 GB 24/7 instance); Business Critical starts at **$0.20/GB-RAM/hr** (~**$146/GB-mo**, 2 GB min). | **Free-forever AuraDB Free ($0, no card):** max **200,000 nodes**, **400,000 relationships**, **1 GB storage**; auto-pauses after 72 hrs of inactivity (deleted after 30 days paused). |
| 🐯 **[TigerGraph Cloud](https://tigergraph.com)** | Distributed native parallel graph database and analytics platform built for deep multi-hop relationship traversal, entity resolution, and real-time enterprise knowledge graphs. | **$1B+** valuation / **~$14M** est. annual revenue | TigerGraph Savanna compute starts at **$1.00/hr** (`TG-00`: 2 vCPU, 16 GB RAM; `TG-0` $2/hr; `TG-1` $4/hr) plus **$0.025/GB-mo** storage. | **Free Savanna Trial ($0/mo):** 1 R/W + 2 RO workspaces (up to **32 vCPU / 256 GB RAM**, 1 manual backup); Classic Free Tier allows **1 cluster** (max 16 vCPU, stops after 1 hr idle, deleted after 7 days). |
| 🧩 **[Ontotext GraphDB (Cloud & Enterprise)](https://ontotext.com)** | Semantic graph database and RDF triple store engineered for large-scale SPARQL querying, OWL 2 inferencing, text mining, and LLM knowledge graph grounding. | **~$18.6M** est. combined Graphwise revenue (Ontotext ~$11M–$12M standalone) | AWS Marketplace GraphDB Enterprise 12-Core Cluster listed at **$95,000/yr** (or EC2 BYOL/hourly AMI plus underlying AWS compute & storage costs). | **Free-forever GraphDB Free ($0, license key required for v11+):** **unlimited RDF statements/triples**, capped at **2 concurrent queries** (single-core, no HA clustering or enterprise connectors). |
| 🎯 **[PoolParty Semantic Suite](https://poolparty.biz)** | Enterprise taxonomy, ontology, and knowledge graph management platform combining NLP text extraction with W3C SKOS/RDF semantic standards. | **~$18.6M** est. combined Graphwise revenue (200+ enterprise customers) | Server-based annual subscriptions range from **~$21,000–$44,000/yr**, perpetual licenses **$36,000–$70,500**, or SaaS cloud plans from **~$1,900–$4,100/mo** (industry benchmarks). | **Public live online thesaurus demo** (interactive sandbox) + **scoped PoC / Semantic AI Starter Kit trial** arranged via sales (no self-serve free-forever tier). |
| ⭐ **[Stardog](https://stardog.com)** | Enterprise Knowledge Graph and data fabric platform combining W3C RDF/OWL reasoning, virtual graph virtualization across SQL/NoSQL silos, and neuro-symbolic AI. | **~$13M–$15M** est. annual revenue ($23M VC funding) | AWS Marketplace software metering starts at **$5.553/hr** (`m5.2xlarge` software fee + EC2 infra), with reported federal/enterprise contracts starting around **$41,000–$95,000+/yr**. | **Free-forever Stardog Cloud Free ($0):** shared hosting, up to **1M stored edges**, **3 databases**, and **3 Voicebox DBs**; plus a **30-day free trial** on AWS Marketplace. |
| 🛡️ **[TopBraid EDG (TopQuadrant)](https://topquadrant.com)** | Enterprise Data Governance and semantic knowledge graph platform powered by W3C SHACL, OWL, and SKOS standards for taxonomy, ontology, and metadata management. | **~$4.1M** est. annual revenue (Seed-backed) | Annual enterprise subscription priced by seat type (full authoring seats vs. read-only *TopBraid Explorer*), modules, and data scale (no public rate card; quote-based via TopQuadrant or Azure Marketplace). | **Request-based evaluation license** (typically **30-day** server trial/PoC via sales) plus permanently free **TopBraid Composer Free Edition** desktop tool for basic RDF/OWL editing. |
| 🤖 **[Diffbot Knowledge Graph](https://diffbot.com)** | Web-scale AI-constructed knowledge graph extracting billions of entities, facts, and relationships from the public web via natural language processing and computer vision. | **~$3.1M–$3.8M** est. annual revenue ($12.5M–$13M funding) | Startup Plan starts at **$299/mo** (**250,000 credits/mo**, 5 req/sec; KG entity query/enhance = 25 credits/record); Plus Plan is **$899/mo** (1M credits/mo, 25 req/sec). | **Free-forever Free Plan ($0, no card):** **10,000 credits/month** (~400 KG entity records at 25 credits/record), rate-limited to **5 calls/minute** (Students program unlocks Startup tier free). |
| 🗂️ **[Metaphor](https://metaphor.io)** | Modern data catalog and semantic metadata knowledge graph connecting technical lineage, business glossaries, and social context across enterprise data stacks. | **~$880K** est. pre-acquisition revenue ($10.3M funding; IP acquired by KPMG in Apr 2025) | Enterprise contract via AWS Marketplace Private Offers or direct sales using upfront commitment units, contract duration, and metadata/seat scope (no public list price). | **No self-serve free tier or automated trial:** guided product demos and scoped **PoC evaluations** are arranged directly through sales (`sales@metaphor.io`) or AWS Marketplace. |

## 🛠️ Open-Source GitHub Projects

- **[LightRAG (`HKUDS/LightRAG`)](https://github.com/HKUDS/LightRAG)** [![GitHub_Stars](https://img.shields.io/github/stars/HKUDS/LightRAG?style=social&color=white)](https://github.com/HKUDS/LightRAG/stargazers)  
  Fast, lightweight open-source GraphRAG framework integrating dual-level knowledge graph retrieval with vector search for accurate multi-hop AI reasoning.

- **[Microsoft GraphRAG (`microsoft/graphrag`)](https://github.com/microsoft/graphrag)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/graphrag?style=social&color=white)](https://github.com/microsoft/graphrag/stargazers)  
  Pioneering open-source modular graph-based Retrieval-Augmented Generation system using LLMs to extract entity/relationship graphs and hierarchical community summaries from text.

- **[Cognee (`topoteretes/cognee`)](https://github.com/topoteretes/cognee)** [![GitHub_Stars](https://img.shields.io/github/stars/topoteretes/cognee?style=social&color=white)](https://github.com/topoteretes/cognee/stargazers)  
  Open-source AI memory and semantic knowledge-graph engine transforming unstructured documents and structured data into interconnected graphs for LLM agents.

- **[Graphiti (`getzep/graphiti`)](https://github.com/getzep/graphiti)** [![GitHub_Stars](https://img.shields.io/github/stars/getzep/graphiti?style=social&color=white)](https://github.com/getzep/graphiti/stargazers)  
  Open-source framework for building real-time, temporally aware knowledge graphs that continuously track evolving facts and entity relationships for AI agents.

- **[Dgraph (`dgraph-io/dgraph`)](https://github.com/dgraph-io/dgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/dgraph?style=social&color=white)](https://github.com/dgraph-io/dgraph/stargazers)  
  Distributed, horizontal-scaling native GraphQL and RDF-inspired graph database built in Go for low-latency transactional and semantic queries.

- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Industry-standard open-source labeled property graph database featuring the Cypher query language, ACID transactions, vector indexing, and extensive GraphRAG integrations.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform and semantic context layer connecting schemas, lineage, business glossaries, and data quality for humans and AI agents.

- **[Cayley (`cayleygraph/cayley`)](https://github.com/cayleygraph/cayley)** [![GitHub_Stars](https://img.shields.io/github/stars/cayleygraph/cayley?style=social&color=white)](https://github.com/cayleygraph/cayley/stargazers)  
  Open-source Go graph database inspired by Google's Freebase/Knowledge Graph, supporting Linked Data RDF quads and multiple pluggable storage backends.

- **[ArangoDB (`arangodb/arangodb`)](https://github.com/arangodb/arangodb)** [![GitHub_Stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers)  
  Native multi-model database combining graphs, documents, and key-values with AQL graph traversals, Pregel algorithms, and built-in vector search.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata and enterprise knowledge graph platform uniting business glossaries, entity domains, ownership, and fine-grained lineage.

- **[NebulaGraph (`vesoft-inc/nebula`)](https://github.com/vesoft-inc/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/vesoft-inc/nebula?style=social&color=white)](https://github.com/vesoft-inc/nebula/stargazers)  
  Distributed, open-source graph database engineered to store and traverse super-large graphs with hundreds of billions of vertices and trillions of edges at low latency.

- **[AntV G6 (`antvis/G6`)](https://github.com/antvis/G6)** [![GitHub_Stars](https://img.shields.io/github/stars/antvis/G6?style=social&color=white)](https://github.com/antvis/G6/stargazers)  
  High-performance JavaScript/TypeScript graph visualization and visual analytics framework for interactive knowledge graph exploration in the browser.

- **[Sigma.js (`jacomyal/sigma.js`)](https://github.com/jacomyal/sigma.js)** [![GitHub_Stars](https://img.shields.io/github/stars/jacomyal/sigma.js?style=social&color=white)](https://github.com/jacomyal/sigma.js/stargazers)  
  WebGL-accelerated JavaScript library built to render and explore massive knowledge graphs with thousands of nodes and edges smoothly in the browser.

- **[Cytoscape.js (`cytoscape/cytoscape.js`)](https://github.com/cytoscape/cytoscape.js)** [![GitHub_Stars](https://img.shields.io/github/stars/cytoscape/cytoscape.js?style=social&color=white)](https://github.com/cytoscape/cytoscape.js/stargazers)  
  Open-source graph theory and network visualization library in JavaScript supporting rich layouts, styling, and interactive ontology/KG analysis.

- **[FalkorDB (`FalkorDB/FalkorDB`)](https://github.com/FalkorDB/FalkorDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FalkorDB/FalkorDB?style=social&color=white)](https://github.com/FalkorDB/FalkorDB/stargazers)  
  Ultra-fast GraphBLAS-powered property graph database using sparse adjacency matrices and openCypher, purpose-built as a low-latency knowledge graph backend for GraphRAG.

- **[KAG (`OpenSPG/KAG`)](https://github.com/OpenSPG/KAG)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenSPG/KAG?style=social&color=white)](https://github.com/OpenSPG/KAG/stargazers)  
  Knowledge Augmented Generation framework built on OpenSPG and LLMs to enable logical-form reasoning, mutual indexing, and factual Q&A over domain knowledge graphs.

- **[JanusGraph (`JanusGraph/janusgraph`)](https://github.com/JanusGraph/janusgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/JanusGraph/janusgraph?style=social&color=white)](https://github.com/JanusGraph/janusgraph/stargazers)  
  Scalable, open-source distributed graph database optimized for massive graphs backed by Apache Cassandra, HBase, or ScyllaDB with Gremlin traversal support.

- **[Apache AGE (`apache/age`)](https://github.com/apache/age)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/age?style=social&color=white)](https://github.com/apache/age/stargazers)  
  Open-source PostgreSQL extension enabling users to run openCypher property graph queries and model semantic relationships directly inside relational PostgreSQL databases.

- **[Memgraph (`memgraph/memgraph`)](https://github.com/memgraph/memgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers)  
  High-throughput, in-memory open-source property graph database written in C++ compatible with Neo4j Bolt and openCypher for real-time streaming knowledge graphs.

- **[TypeDB (`typedb/typedb`)](https://github.com/typedb/typedb)** [![GitHub_Stars](https://img.shields.io/github/stars/typedb/typedb?style=social&color=white)](https://github.com/typedb/typedb/stargazers)  
  Open-source polymorphic database with an expressive conceptual type system (entities, relations, attributes) and automated rule-based reasoning for complex knowledge graphs.

- **[Kuzu (`kuzudb/kuzu`)](https://github.com/kuzudb/kuzu)** [![GitHub_Stars](https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white)](https://github.com/kuzudb/kuzu/stargazers)  
  Ultra-fast, embeddable property graph database (the "DuckDB of graph databases") supporting Cypher, vector search, and full-text search *(note: upstream repository is archived)*.

- **[nano-graphrag (`gusye1234/nano-graphrag`)](https://github.com/gusye1234/nano-graphrag)** [![GitHub_Stars](https://img.shields.io/github/stars/gusye1234/nano-graphrag?style=social&color=white)](https://github.com/gusye1234/nano-graphrag/stargazers)  
  Clean, hackable, and lightweight Python implementation of GraphRAG for rapid prototyping of LLM entity extraction and community-summary retrieval.

- **[TerminusDB (`terminusdb/terminusdb`)](https://github.com/terminusdb/terminusdb)** [![GitHub_Stars](https://img.shields.io/github/stars/terminusdb/terminusdb?style=social&color=white)](https://github.com/terminusdb/terminusdb/stargazers)  
  Open-source document and knowledge graph database featuring Git-like branching, merging, diffing, time travel, and strict JSON/OWL schema enforcement.

- **[Apache HugeGraph (`apache/hugegraph`)](https://github.com/apache/hugegraph)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hugegraph?style=social&color=white)](https://github.com/apache/hugegraph/stargazers)  
  High-performance distributed graph database supporting 100+ billion vertices and edges, Gremlin/Cypher querying, and Graph-AI ecosystem integrations.

- **[Splink (`moj-analytical-services/splink`)](https://github.com/moj-analytical-services/splink)** [![GitHub_Stars](https://img.shields.io/github/stars/moj-analytical-services/splink?style=social&color=white)](https://github.com/moj-analytical-services/splink/stargazers)  
  Fast, scalable probabilistic entity resolution and record linkage library across DuckDB, Spark, and SQL backends—critical for deduplicating entities in knowledge graphs.

- **[RDFLib (`RDFLib/rdflib`)](https://github.com/RDFLib/rdflib)** [![GitHub_Stars](https://img.shields.io/github/stars/RDFLib/rdflib?style=social&color=white)](https://github.com/RDFLib/rdflib/stargazers)  
  Standard open-source Python library for creating, parsing, serializing, and querying RDF graphs, OWL ontologies, and SPARQL endpoints.

- **[OpenSPG (`OpenSPG/openspg`)](https://github.com/OpenSPG/openspg)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenSPG/openspg?style=social&color=white)](https://github.com/OpenSPG/openspg/stargazers)  
  Semantic-enhanced Programmable Graph (SPG) engine by Ant Group and OpenKG combining domain-constrained schema modeling with fact-and-logic fusion.

- **[Apache TinkerPop (`apache/tinkerpop`)](https://github.com/apache/tinkerpop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/tinkerpop?style=social&color=white)](https://github.com/apache/tinkerpop/stargazers)  
  Vendor-neutral open-source graph computing framework and Gremlin traversal language powering numerous distributed property graph databases.

- **[Oxigraph (`oxigraph/oxigraph`)](https://github.com/oxigraph/oxigraph)** [![GitHub_Stars](https://img.shields.io/github/stars/oxigraph/oxigraph?style=social&color=white)](https://github.com/oxigraph/oxigraph/stargazers)  
  Fast, lightweight, memory-safe graph database written in Rust implementing W3C SPARQL 1.1 and RDF standards with RocksDB persistence and Python/JS bindings.

- **[PyKEEN (`pykeen/pykeen`)](https://github.com/pykeen/pykeen)** [![GitHub_Stars](https://img.shields.io/github/stars/pykeen/pykeen?style=social&color=white)](https://github.com/pykeen/pykeen/stargazers)  
  Python library for training and evaluating knowledge graph embedding models (TransE, RotatE, ComplEx, etc.) for link prediction and entity alignment.

- **[Protégé (`protegeproject/protege`)](https://github.com/protegeproject/protege)** [![GitHub_Stars](https://img.shields.io/github/stars/protegeproject/protege?style=social&color=white)](https://github.com/protegeproject/protege/stargazers)  
  Stanford's flagship open-source ontology editor and knowledge-base framework for authoring formal OWL 2 ontologies, class hierarchies, and SWRL rules.

- **[Apache Jena (`apache/jena`)](https://github.com/apache/jena)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/jena?style=social&color=white)](https://github.com/apache/jena/stargazers)  
  Comprehensive open-source Java framework for building Semantic Web and Linked Data applications with TDB2 triple storage, OWL/RDFS reasoners, and Fuseki SPARQL endpoints.

- **[Neo4j GraphRAG Python (`neo4j/neo4j-graphrag-python`)](https://github.com/neo4j/neo4j-graphrag-python)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j-graphrag-python?style=social&color=white)](https://github.com/neo4j/neo4j-graphrag-python/stargazers)  
  Official Python package for building Knowledge Graph construction pipelines and hybrid vector/graph RAG retrievers backed by Neo4j.

- **[Ontop (`ontop/ontop`)](https://github.com/ontop/ontop)** [![GitHub_Stars](https://img.shields.io/github/stars/ontop/ontop?style=social&color=white)](https://github.com/ontop/ontop/stargazers)  
  Leading open-source Virtual Knowledge Graph (VKG) system exposing relational SQL databases as SPARQL-queryable RDF ontologies via R2RML mappings without data duplication.

- **[Virtuoso Open-Source Edition (`openlink/virtuoso-opensource`)](https://github.com/openlink/virtuoso-opensource)** [![GitHub_Stars](https://img.shields.io/github/stars/openlink/virtuoso-opensource?style=social&color=white)](https://github.com/openlink/virtuoso-opensource/stargazers)  
  High-performance hybrid RDBMS and RDF quad-store capable of hosting multi-billion-triple semantic knowledge graphs (powering DBpedia) with SPARQL and SQL access.

- **[QLever (`ad-freiburg/qlever`)](https://github.com/ad-freiburg/qlever)** [![GitHub_Stars](https://img.shields.io/github/stars/ad-freiburg/qlever?style=social&color=white)](https://github.com/ad-freiburg/qlever/stargazers)  
  Ultra-fast RDF and SPARQL graph engine capable of indexing and querying over a trillion triples (including full Wikidata and OpenStreetMap) on a single machine.

- **[OWL API (`owlcs/owlapi`)](https://github.com/owlcs/owlapi)** [![GitHub_Stars](https://img.shields.io/github/stars/owlcs/owlapi?style=social&color=white)](https://github.com/owlcs/owlapi/stargazers)  
  Reference open-source Java API and parser/serializer suite for creating, manipulating, and reasoning over W3C OWL 2 ontologies.

- **[LinkML (`linkml/linkml`)](https://github.com/linkml/linkml)** [![GitHub_Stars](https://img.shields.io/github/stars/linkml/linkml?style=social&color=white)](https://github.com/linkml/linkml/stargazers)  
  Flexible Linked Data Modeling Language compiling YAML schemas into OWL/RDF, SHACL, JSON Schema, SQL DDL, and Python classes.

- **[Comunica (`comunica/comunica`)](https://github.com/comunica/comunica)** [![GitHub_Stars](https://img.shields.io/github/stars/comunica/comunica?style=social&color=white)](https://github.com/comunica/comunica/stargazers)  
  Modular TypeScript/JavaScript federated query engine for executing SPARQL and GraphQL queries across decentralized Linked Data and Solid pods.

- **[Eclipse RDF4J (`eclipse-rdf4j/rdf4j`)](https://github.com/eclipse-rdf4j/rdf4j)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-rdf4j/rdf4j?style=social&color=white)](https://github.com/eclipse-rdf4j/rdf4j/stargazers)  
  Modular open-source Java framework for parsing, storing, inferencing, and querying RDF knowledge graphs with SHACL validation and SPARQL 1.1 support.

- **[pySHACL (`RDFLib/pySHACL`)](https://github.com/RDFLib/pySHACL)** [![GitHub_Stars](https://img.shields.io/github/stars/RDFLib/pySHACL?style=social&color=white)](https://github.com/RDFLib/pySHACL/stargazers)  
  Open-source Python validator implementing the W3C Shapes Constraint Language (SHACL) to enforce structural and semantic data quality on RDF knowledge graphs.

- **[Morph-KGC (`morph-kgc/morph-kgc`)](https://github.com/morph-kgc/morph-kgc)** [![GitHub_Stars](https://img.shields.io/github/stars/morph-kgc/morph-kgc?style=social&color=white)](https://github.com/morph-kgc/morph-kgc/stargazers)  
  High-performance Python engine using mapping partitions to materialize RDF knowledge graphs at scale from relational and semi-structured data via R2RML and RML.

- **[RMLMapper (`RMLio/rmlmapper-java`)](https://github.com/RMLio/rmlmapper-java)** [![GitHub_Stars](https://img.shields.io/github/stars/RMLio/rmlmapper-java?style=social&color=white)](https://github.com/RMLio/rmlmapper-java/stargazers)  
  Open-source Java RML processor that executes declarative RML mapping rules to transform heterogeneous CSV, JSON, XML, and SQL sources into RDF Linked Data.

## 🤝 How to Contribute

Pull requests are welcome! Please ensure any added SaaS platform or open-source repository is active, includes factual descriptions, verified pricing/licensing details, and direct links to official sites or GitHub repositories.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Semantic-Knowledge-Graph&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Semantic-Knowledge-Graph&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Semantic-Knowledge-Graph&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Semantic-Knowledge-Graph&type=date&legend=top-left)

## ℹ️ Disclaimer

Pricing, free tier limits, revenue/valuation figures, and GitHub Stars_Counts are snapshots compiled from public sources as of December 2026 and are subject to change by their respective vendors and maintainers.

## 💖 Support

Thank you for exploring **Awesome-Semantic-Knowledge-Graph**! 🙏 If you found this curated list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your network.

☕ You can also support ongoing curation and maintenance by buying a coffee via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).
