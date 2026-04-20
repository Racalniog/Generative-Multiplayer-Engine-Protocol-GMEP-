Here is the complete English translation of the technical specification for Project Nexus: Generative Multiplayer Engine Protocol (GMEP) .

---

Game Design Document (GDD) v0.9.3

Project Title: Project Nexus: Generative Multiplayer Engine Protocol (GMEP)
Lead Architect: Expert Systems AI
Document Classification: Technical Specification / Protocol Definition

---

1. Executive Summary

GMEP is not a game in the traditional sense; it is a decentralized reality consensus protocol masquerading as a text-based multiplayer fantasy simulation. The "Game World" is an emergent, fluid Large Language Model (LLM) state vector derived from the aggregated, validated inputs of up to 1,000 concurrent players.

The core innovation lies in the inversion of the client-server model. Instead of the server generating text for the player, the player's local hardware generates the world, and the server acts as a strict Causal Validator and Global Memory Cache.

The player does not "play" a character. They act as a Nexus Node: a localized inferencing engine that hallucinates potential future states of the world. The GMEP protocol resolves the entropic chaos of 1,000 parallel hallucinations into a single, canonical, causally consistent timeline via Semantic Vector Reconciliation (SVR) .

---

2. System Architecture

2.1 Hybrid Inference Model (Worker-Node / Canonical Server)

Component Role Technical Specification
Worker-Node Local LLM inference on player hardware (RTX 5080, RTX 4060, Apple Neural Engine, Snapdragon 8 Gen 4 NPU). Containerized runtime (Ollama/Llama.cpp). Model: Nexus-7B-Spec (Pruned Llama-3 8B or Mistral 7B v0.3 with LoRA for fantasy lore).
Canonical Server Central coordinator. Not an LLM. Responsible for vector comparison, conflict resolution (Consensus Engine), persistence, and broadcast of "Causal Deltas."
Canon Database Immutable history of accepted reality. PostgreSQL + pgvector (HNSW Index). Stores not just text, but the state vector of every relevant object (Entity_ID, Embedding, Temporal Hash).

2.2 Delta-Sync Protocol (DSP)

The protocol never transmits raw text from server to client or vice versa for world simulation.

1. Local Generation: Player interacts with local LLM. Prompt: [World State Vector (WSV) Delta t-1] + [Player Action Embedding]. LLM generates local description ("You open the door. Behind it is an empty chamber.").
2. Semantic Extraction: The client extracts a structured JSON payload with vectors.
   · Action_Vector: embed("Player opens door #45")
   · Consequence_Vector: embed("Room #46 is empty")
3. Hash Check: Client sends SHA3(Action_Vector + Consequence_Vector) to server.
4. Validation: Server checks hash against the Causal Graph. If the action is causally possible (door was previously closed, player was in the room), the server accepts the proposal and stores the vectors as the new "Truth."

2.3 Global Lore Database (State of Reality)

The database stores the world as a weighted, multi-dimensional graph.

· Objects/Entities: Every noun with persistent meaning (e.g., King_Arthur_ID: 0x4A3F) has a primary Canonical Embedding.
· Access: Upon entering a region, Worker-Nodes download the Local Subgraph (radius around the player's position) as a compressed .safetensors file or vector list.

---

3. Core Mechanics (The Metagame)

3.1 World Seeding

The administrator injects a Genesis Prompt.
Prompt: "A high medieval world. The king is wise but old. A plague is spreading in the north. There are rumors of magic in the west."

Protocol Action: The server decomposes the prompt into approximately 5,000 "Anchor Embeddings." These form the Stability Skeleton of the world. Each seeding generates a private World_Seed_Hash defining the cryptography for lore rights.

3.2 Semantic Conflict Resolution (Causal Consistency)

This is the most critical algorithm of the protocol. With 1,000 players, there will be dozens of contradictory state changes every second (Player A: "King lives", Player B: "King is murdered").

Solution Approach: Causal Vector Voting & Temporal Locking.

Parameter Calculation Description
Vector Proximity Cosine_Sim(A_Embedding, B_Embedding) How similar are the triggers? (Both refer to King_ID).
Causal Prerequisite Check_Dependency_Graph(Action) King lives is prerequisite for King dies. Event B cannot overwrite A without following the sequence.
Entropy Factor (E-Factor) 0.0 to 1.0 Causal Consistency Score.
Consensus Threshold Sum(Node_Trust_Weight) Number of players who independently confirm the event.

Process "Regicide Paradox":

1. T=0: Node_1 (Player A) reports: [Action: "Observe King"] -> Status: Alive (Canonical)
2. T=1: Node_2 (Player B) reports: [Action: "Assassinate King"]. Server checks Causal Pre-req: King_Alive == True. Check OK.
3. T=1 (Parallel): Node_3 (Player C) reports: [Action: "See King at breakfast"].
4. Conflict: B generates Delta (King_Dead). C generates Delta (King_Alive).
5. Resolution (Vector Voting):
   · Server compares the Trajectories of Vectors.
   · Since the king has been "Alive" for the last 1000 ticks, the vector for "Death" is a High-Entropy Outlier (E-Factor near 1.0).
   · Rule: A High-Entropy Outlier requires Massive Consensus (e.g., 30 players confirm the murder within 60 seconds) OR a confirmed Lore Decay Chain (e.g., "Poisoning symptoms" -> "Sickness" -> "Death").
   · Result: The server rejects Node_2's assassination as Non-Canonical Bleed (Local hallucination of the client). The King lives on. Node_2 receives the message: "You lunge for the strike, but an inexplicable force (causal logic) stays your hand. The King laughs."

3.3 Lore Decay & Reinforcement

Information decays if it is not part of the active Narrative Reinforcement Loop.

· Short-Term Memory (STM): Vector cluster with Retention_Score < 0.5. Deleted after 1 hour real-time (no player access).
· Long-Term Memory (LTM): Vector cluster with Retention_Score >= 0.95. Persists in Global Lore DB.

Reinforcement Algorithm:
To move an event ("Blacksmith has vanished") into LTM, it must meet the following condition:
Reference_Count * Semantic_Salience > LTM_Threshold

If 100 players say "The King is dead", but all in a 1-minute bot wave, the Anti-Entropy system identifies this as Semantic Spamming (see 5.1). However, if 3 players over 3 days independently interact with the empty throne room and mention the death, King_Dead becomes LTM.

---

4. Hardware Abstraction Layer (HAL)

The protocol scales the "Resolution of Reality" based on the TFLOPS performance of the Worker-Node.

Device Class Model Precision Context Length Mechanical Role Server Compensation
Titan Node (RTX 5080/4090, 24GB+) FP16 / 4-bit 32k tokens World Builder / Noble. May generate new building blueprints and complex dialogue trees. High voting weight in conflicts.
Warrior Node (RTX 3060, Laptop 4060, 8GB) Q4_K_M (4-bit) 8k tokens Action Resolver. Combat, crafting, interaction with existing objects. Standard voting weight.
Peasant Node (Smartphone NPU) Q2_K (2-bit) or API-Fallback 2k tokens Observer / Echo. Processes only existing vectors, minimal capacity to push new vectors. Low voting weight. Serves as validator for "Witness Testimony."

Technical Implementation: The client queries vulkaninfo or Metal Device-ID. The server sends only the .gguf layers that the Node can process.

---

5. Governance & Anti-Entropy

5.1 Protection Against Semantic Spamming & "Chaos Monkey"

Problem: 500 bots attempt to flood the world with "The sky is made of cheese."

Countermeasures (Protocol Level):

1. Causal Distance Filter: The server calculates the Cosine Distance between the new vector (sky_is_cheese) and the Global Anchor Vector (sky_is_air). If the distance exceeds the threshold MAX_SEMANTIC_DRIFT = 0.85, the proposal is immediately rejected before any consensus mechanism is triggered.
2. LLM-based Judge (Oracle Microservice): Every 5 seconds, the server randomly selects 1% of incoming deltas for a Consistency Check.
   · A small, server-hosted model (e.g., Phi-3 Medium 4-bit) receives the prompt: [Last World State] -> [Proposed Change]. Question: "Is this a logically consistent consequence of the previous state in a fantasy setting?"
   · If Confidence < 0.7, the player node is penalized with a Variance Penalty (voting weight drops to 0.1 for 30 min).

5.2 Node Reputation System

Every Worker-Node has a secret Trust_Score (between 0.1 and 1.5).

· Gain: Generating content that receives confirmation from other nodes (Collaborative Storytelling).
· Loss: Generating content marked as Entropy by the Canonical Server or LLM-Judge.

---

6. Economics & Scalability (Peer-to-Peer Lore-Sharing)

Centralized inference costs for 1,000 players would be prohibitive (> $300/h). GMEP solves this via Lore Torrenting.

6.1 P2P Delta Broadcasting

When Node A generates a new vector (Tavern is burning) and the server validates it, the server does not distribute this vector to the other 999 players.

Instead:

1. Server sends an Announcement Message to nodes in geographical game proximity: New_Hash: 0x7B3F....
2. Node B (nearby) queries: "I lack Hash 0x7B3F."
3. P2P Transfer: Node A (or another seeder) sends the vector (512 Bytes) directly to Node B via WebRTC Data Channel.

6.2 Economic Incentives (Optional)

· Bandwidth Mining: Players distributing vectors to peers receive Nexus Credits.
· Credits are used to temporarily increase Voting Weight on world events (influencing reality without violating entropy rules).

6.3 Technical Specification: Server Load Reduction

Scenario Centralized Traffic (Without GMEP) GMEP Traffic (P2P)
1000 Players reading "World State" 10 Gbit/s (Textstream) 1 Mbit/s (Hash/Vector Updates)
Player interacts 1 Request -> 1 Response 1 Request -> Broadcast Hash
Cost Model Unfeasible Operable on a single Hetzner AX102

---

7. Final Remarks on Causal Consistency with 1000 Players

The deep treatment of temporal logic is not achieved by a global clock but by a Lamport Timestamp per Entity Cluster.

Paradigm:
Players in City A experience time faster or slower than players in Dungeon B. Causality is only enforced when the Light Cones of the two groups intersect (e.g., a player from A travels to B).

At that moment, the server performs a State Merge:
State_A(t=5000) + State_B(t=1200) = Merged_State

Here, Semantic Conflict Resolution activates again: The server searches for the Path of Least Causal Rupture. This allows a narrative sense of time similar to "Relativity" in real physics but prevents absolute paradoxes. The system is Eventual Causal Consistency — it is designed for the "Truth" to crystallize over time, not for it to be perfect in real-time.
