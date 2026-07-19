# Domain Problems, Core Concepts & Companies

A reference map of algorithmic/engineering problems across domains — what each problem needs conceptually, and which companies work on it.

---

## Manufacturing

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **MRP (Material Requirements Planning)** | Convert a production plan into dated purchase/production orders | BOM (tree/DAG structure), tree traversal, topological sort (low-level coding), netting, lot-sizing (L4L, EOQ, Wagner-Whitin DP), lead-time offsetting, regenerative vs net-change recompute strategy | SAP, Oracle NetSuite, Synapse Innovation (UM SaaS Cloud), Odoo, Fishbowl, Katana MRP |
| **BOM traversal / explosion** | Break a finished product down into all required components and quantities | Tree/DAG modeling, recursion, recursive SQL CTEs, indegree/topological sort for multi-parent components | Same as above; also PLM vendors — PTC (Windchill), Siemens Teamcenter |
| **Job shop scheduling** | Sequence operations across machines to minimize makespan/lateness | Constraint satisfaction, priority dispatch rules, branch-and-bound, constraint programming (CP-SAT), NP-hardness | Siemens Opcenter, Rockwell FactoryTalk, Google OR-Tools (open toolkit), Synapse Innovation (UMGantt) |
| **Capacity Requirements Planning (CRP)** | Verify a materials plan is feasible against finite machine/labor capacity | Finite-capacity scheduling, load-leveling heuristics, linear programming | SAP APO/PP-DS, Kinaxis, o9 Solutions |
| **Line balancing** | Distribute tasks across workstations for roughly equal cycle time | Bin-packing variants, heuristics (ranked positional weight) | Toyota Production System tooling, Proplanner, Siemens |
| **Cutting stock / nesting** | Minimize waste when cutting raw material into required shapes | Column generation, 2D/3D bin packing, LP relaxation | SigmaNEST, Autodesk Fusion nesting, sheet-metal ERP vendors |
| **Vehicle routing (VRP)** | Plan delivery/pickup routes minimizing distance/time/cost | TSP generalization, 2-opt local search, Clarke-Wright savings, metaheuristics | Shippio, Route4Me, OptimoRoute, UPS ORION |
| **Inventory optimization** | Determine safety stock, reorder points, batch sizes | Wagner-Whitin DP, (s,S) policy, newsvendor model, stochastic demand modeling | Blue Yonder, o9 Solutions, RELEX, SAP IBP |
| **Predictive maintenance** | Predict machine failure before it happens | Time-series modeling, survival analysis, anomaly detection (isolation forest, autoencoders) | Siemens, GE Digital, Uptake, PTC ThingWorx |
| **Demand forecasting** | Predict future sales/demand to drive the MPS | ARIMA, exponential smoothing, gradient boosting, transformer-based forecasters | Blue Yonder, o9, SAP IBP, Kinaxis |
| **Warehouse slotting/picking** | Optimal item placement and pick-path ordering in a warehouse | TSP-like routing, ABC-classification heuristics | Manhattan Associates, Körber, Fetch Robotics |

---

## Fintech / Payments (e.g. PayPay)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Wallet balance consistency** | Prevent race conditions on concurrent debit/credit of the same account | Mutex/row-locking, optimistic concurrency (CAS), event sourcing | PayPay, Stripe, Square, Adyen |
| **Idempotency handling** | Prevent duplicate charges on retried requests | Idempotency keys, request hashing, dedup storage | All payment processors — Stripe, PayPay, Braintree |
| **Double-entry ledger** | Guarantee every transaction balances and is immutable/auditable | Append-only log, derived balances (not mutable fields) | PayPay, Stripe (Ledger API), banks generally |
| **Settlement / reconciliation** | Batch-match transactions between internal system and bank/card network | Netting (same pattern as MRP netting), set-matching/diffing | PayPay, Visa/Mastercard networks, banks |
| **Rate limiting** | Protect payment APIs from abuse/overload | Token bucket, leaky bucket, sliding window counters | All API-facing fintechs |
| **Fraud detection** | Flag suspicious transactions in real time | Rule engines, anomaly detection (isolation forest, z-score), graph analysis (shared device/card links) | PayPay, Stripe Radar, Sift |
| **Distributed transactions** | Keep wallet/merchant/notification services consistent without one DB transaction | Saga pattern, two-phase commit, outbox pattern | Any microservice-based fintech — PayPay, Stripe |

---

## C2C Marketplace (e.g. Mercari)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Search & ranking** | Return relevant listings ranked by relevance, freshness, trust | Inverted index, TF-IDF/BM25 scoring, learning-to-rank | Mercari, eBay, Yahoo Auctions |
| **Recommendation** | Suggest related/similar listings | Collaborative filtering (matrix factorization), embeddings/content-based similarity | Mercari, Amazon, eBay |
| **Buyer/seller matching** | Match demand to supply, auto-suggest pricing | Bipartite matching, matching-market algorithms | Mercari, StockX |
| **Dynamic pricing / price suggestion** | Suggest listing price from comparable sold items | Regression models, nearest-neighbor comparables | Mercari, StockX, real-estate Zillow-style platforms |
| **Image-based categorization** | Auto-tag category from listing photo | CNN image classification, transfer learning | Mercari, eBay |
| **Escrow / hold-and-release payments** | Hold buyer funds until delivery confirmed, then release to seller | State machines, ledger + idempotency patterns (shared with fintech) | Mercari, eBay, Airbnb |
| **Fraud/counterfeit detection** | Detect fake listings or fraudulent buyers | Same toolkit as fintech fraud detection | Mercari, eBay, StockX |

---

## Personal Finance / Accounting SaaS (e.g. Money Forward)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Bank/account aggregation** | Unify transactions from many bank/card APIs into one view | ETL pipelines, schema normalization, dedup/reconciliation | Money Forward, Plaid, Mint (legacy) |
| **Transaction categorization** | Auto-tag transactions (e.g. "Starbucks" → Dining) | Rule-based classification → text classification ML | Money Forward, Mint, YNAB |
| **Budget forecasting** | Predict next period's spending by category | Time-series forecasting (exponential smoothing, ARIMA, Prophet) | Money Forward, YNAB |
| **Double-entry bookkeeping engine** | Core accounting correctness | Append-only ledger (shared pattern with fintech) | Money Forward Cloud Accounting, Freee, QuickBooks, Xero |
| **Payroll calculation** | Tax brackets, deductions, social insurance computation | Rule-engine / decision-table evaluation, precise business-rule modeling | Money Forward Cloud Payroll, Freee, Gusto |
| **Anomaly detection on spending** | Flag unusual transactions | Statistical anomaly detection (z-score, moving average + std dev bands) | Money Forward, Mint |

---

## Search & Information Retrieval at Scale (e.g. Google, web search)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Web-scale inverted index** | Answer keyword queries against billions of documents in milliseconds | Inverted index, tokenization, sharding, distributed merge | Google, Bing, Elastic, Algolia |
| **Relevance ranking (PageRank & beyond)** | Order results by importance/relevance, not just keyword match | Graph eigenvector methods (PageRank), learning-to-rank, BM25 | Google, Bing |
| **Web crawling at scale** | Discover and refresh billions of pages efficiently and politely | Graph traversal (BFS/priority queues), politeness/rate-limiting, dedup (SimHash/MinHash) | Google, Common Crawl, Bing |
| **Approximate Nearest Neighbor (ANN) search** | Find "most similar" vectors among billions in sub-second time | Vector embeddings, HNSW graphs, product quantization, locality-sensitive hashing | Google, Pinecone, Weaviate, Meta (FAISS) |

This is a genuinely deep, rewarding rabbit hole — it's the same "index + rank" pattern underneath every search box you've ever used, and ANN search specifically is now the backbone of every LLM retrieval/RAG system too.

---

## Real-time Dispatch & Ride-hailing (e.g. Uber, Grab, DiDi)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Driver-rider matching** | Match the best available driver to a rider in real time, at city scale | Bipartite matching, geospatial indexing (geohash, quadtrees, S2 cells), auction/assignment algorithms | Uber, Lyft, Grab, DiDi |
| **Surge/dynamic pricing** | Balance real-time supply and demand via price | Real-time aggregation, elasticity modeling, sometimes game theory | Uber, Lyft, Grab |
| **ETA prediction** | Predict accurate arrival times under live traffic | Graph shortest-path + ML correction on top (travel-time graphs), spatiotemporal models | Uber, Google Maps, Grab |
| **Geospatial indexing** | Efficiently query "what's near this point" among millions of moving objects | Geohashing, quadtrees/R-trees, Google's S2 geometry library, Uber's H3 | Uber (built H3), Google, Grab |

This whole domain is a live, moving-target extension of the VRP/matching problems from the manufacturing/logistics list — but with hard real-time constraints, which makes it considerably harder and more fun.

---

## Maps, Navigation & Geospatial Routing at Scale (e.g. Mapbox, Google Maps)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Planet-scale shortest path** | Compute driving directions across a graph of hundreds of millions of road segments in milliseconds | Dijkstra/A*, Contraction Hierarchies, bidirectional search, hierarchical graph precomputation | Mapbox, Google Maps, HERE, OSRM (open source) |
| **Map matching** | Snap noisy GPS points onto the actual road a vehicle is on | Hidden Markov Models over the road graph, particle filters | Mapbox, Google, Strava |
| **Isochrone / reachability queries** | "What can I reach within 15 minutes from here?" | Graph traversal with cost budgets (bounded Dijkstra) | Mapbox, TravelTime, Citymapper |
| **Map rendering & tiling** | Render huge vector maps smoothly at any zoom level | Spatial indexing, level-of-detail simplification (Douglas-Peucker), tile pyramids | Mapbox, Google Maps |

A genuinely excellent, deep, and very "computer science" domain — Contraction Hierarchies in particular is one of the most satisfying algorithms to actually implement and see go from "seconds" to "milliseconds."

---

## Distributed Systems & Databases (foundational infra, many companies)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Leader election & consensus** | Get a cluster of machines to agree on one value/leader despite failures | Raft, Paxos, quorum/majority voting | etcd (CoreOS), CockroachDB, Kafka (KRaft), Consul |
| **Distributed transactions across shards** | Commit a transaction atomically across multiple database nodes | Two-phase commit, Saga pattern, distributed snapshot isolation | CockroachDB, Google Spanner, YugabyteDB |
| **Consistent hashing** | Distribute data across nodes so adding/removing a node reshuffles minimal data | Consistent hashing ring, virtual nodes | DynamoDB, Cassandra, Redis Cluster, CDNs |
| **Replication & conflict resolution** | Keep copies of data in sync across regions, resolve concurrent conflicting writes | Vector clocks, CRDTs (Conflict-free Replicated Data Types), eventual consistency models | Riak, Redis, Figma's multiplayer engine, Google Docs |

This is the domain behind almost every large-scale backend you'll ever touch — genuinely one of the most intellectually rewarding areas to go deep on, and directly relevant to your Go/distributed-systems interest and target companies like Woven by Toyota.

---

## Recommendation & Ranking at Massive Scale (e.g. Netflix, YouTube, Spotify)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Large-scale recommendation** | Predict what a user wants next among millions of items | Matrix factorization, two-tower embedding models, collaborative + content-based hybrid | Netflix, YouTube, Spotify, TikTok |
| **Real-time feed ranking** | Rank a personalized feed under strict latency budgets | Candidate generation + re-ranking pipeline, feature stores, online learning | YouTube, TikTok, Facebook, LinkedIn |
| **A/B testing infrastructure** | Reliably measure whether a change actually improves outcomes at scale | Statistical hypothesis testing, sequential testing, variance reduction (CUPED) | Netflix, all large consumer companies |

The "candidate generation → re-rank" two-stage pattern here is one of the most reused architectures in all of large-scale ML systems — genuinely worth understanding deeply.

---

## Social & Professional Graphs (e.g. Facebook, LinkedIn)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **Friend/connection recommendation** | Suggest new connections ("People You May Know") | Graph traversal (2-3 hop neighbors), link prediction, embeddings (Node2Vec) | Facebook, LinkedIn |
| **Community detection** | Find clusters of tightly connected users | Louvain method, spectral clustering, graph partitioning | Facebook, LinkedIn, Twitter/X |
| **Graph storage at scale** | Store and query billions of nodes/edges efficiently | Graph databases (Neo4j), edge-sharding strategies, graph partitioning (METIS) | Facebook (TAO), LinkedIn, Neo4j |

---

## Autonomous Systems & Robotics (e.g. Woven by Toyota, self-driving)

| Problem | What it's solving | Concepts / Prerequisites Needed | Companies working on this |
|---|---|---|---|
| **SLAM (Simultaneous Localization and Mapping)** | Build a map of an unknown environment while tracking your own position in it | Kalman/particle filters, graph optimization (pose graphs), sensor fusion | Woven by Toyota, Waymo, Tesla, iRobot |
| **Path planning under dynamic obstacles** | Plan a safe, smooth route in real time as the world changes | A*, RRT (Rapidly-exploring Random Trees), Dynamic Window Approach | Woven by Toyota, Waymo, robotics generally |
| **Sensor fusion** | Combine noisy signals from camera/lidar/radar/GPS into one reliable estimate | Kalman filters, Bayesian estimation | Woven by Toyota, Waymo, Tesla |

This is genuinely one of the hardest and most rewarding domains on this whole list — directly relevant to your Woven by Toyota pipeline, and a great "stretch" area if you want a standout project.

---

## Recurring cross-domain patterns

These same underlying patterns keep reappearing across every domain above:

| Pattern | Manufacturing example | Other domain examples |
|---|---|---|
| **DAG / dependency traversal + topological sort** | BOM explosion, low-level coding | Package managers (npm/pip/cargo), build systems (Bazel, Make), CI/CD DAGs (Airflow), spreadsheet recalculation |
| **Scheduling under resource constraints** | Job shop scheduling, CRP | OS process scheduling, Kubernetes pod scheduling, Go worker pools, crew/staff rostering |
| **Bin packing / resource allocation** | Line balancing, cutting stock | Cloud VM/container placement, server load balancing |
| **Routing / shortest-path with constraints** | Vehicle routing (VRP) | Mapbox routing, ride-share dispatch (Uber/Lyft), network packet routing |
| **Netting / matching under time-phased constraints** | MRP netting | Fintech settlement/clearing, marketplace buyer-seller matching, cache/CDN invalidation propagation |
| **Append-only ledger + derived state** | (less common in manufacturing) | Payments (PayPay), accounting (Money Forward), escrow (Mercari) |
| **Consensus / agreement despite failure** | (less common in manufacturing) | Distributed databases (Raft/Paxos), blockchain, leader election in any clustered system |
| **Geospatial indexing / "what's nearby"** | Warehouse slotting | Ride-hailing dispatch, maps/routing, delivery ETA, Mercari local pickup features |
| **Embedding + nearest-neighbor search** | (less common in manufacturing) | Search relevance, recommendation systems, RAG/LLM retrieval, marketplace similar-item search |
