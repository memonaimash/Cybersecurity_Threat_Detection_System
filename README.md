# CyberKRR — Cybersecurity Threat Detection System (KRR Project)

A formal **Knowledge Representation & Reasoning (KRR)** web application that connects **enterprise assets**, **vulnerabilities**, **MITRE ATT&CK techniques**, **threat indicators (IOCs/IOAs)**, and **defensive controls** to support explainable threat analysis, attack-chain detection, and defense recommendation.

---

## How This Satisfies All KRR Course Requirements

1. **Represents Domain Knowledge Formally (Not Just a Database):**
   - Implements a **TBox + ABox Ontology & Semantic Knowledge Graph** (`krr_engine/ontology.py`, `krr_engine/knowledge_base.py`) with `subClassOf` taxonomies, class inheritance, inverse object properties (`exploits ↔ exploitedBy`, `mitigates ↔ mitigatedBy`, `exhibitsIndicator ↔ indicatorOf`, `counters ↔ counteredBy`, `monitors ↔ monitoredBy`), and kill-chain `precedes` links.
   - Exportable as standard **RDF / Turtle (`.ttl`)** directly from the UI or `/api/ontology/turtle`.

2. **Applies Multiple Symbolic Reasoning Methods (No LLM Replacement):**
   - **Forward-Chaining Fixpoint Inference (`R1–R8`):** Derives exposures, noisy-OR indicator hypotheses, active threat convergence, multi-stage lateral attack chains, prioritized defensive control recommendations, and an auditable severity verdict.
   - **Defeasible / Non-Monotonic Reasoning (`R2` & `R3`):** Uses negation-as-failure (`¬MitigatedVulnerability`) so active preventive/corrective controls defeat attack exposure rules—and explicitly logs `DEFEATED` rule events in the reasoning trace.
   - **Backward-Chaining Goal Prover (SLD Proof Trees):** Verifies queries like `ActiveThreat(ASSET_WEB_PORTAL, TECH_T1190)` or `RecommendControl(ASSET_WEB_PORTAL, CTRL_PARAM_QUERY)` with a full expandable proof tree.
   - **Abductive Diagnosis & Counterfactual "What-If" Simulation:** Infers likely hidden vulnerabilities from observed indicators alone, and simulates how adding candidate controls breaks attack chains and lowers risk.

3. **Produces Decisions, Recommendations, and Explanations:**
   - Outputs an explicit incident verdict (`CRITICAL_INCIDENT`, `HIGH_EXPOSURE`, `SUSPICIOUS_ACTIVITY`, `MITIGATED_LOW_RISK`), ranked control recommendations (`P1 - IMMEDIATE`, `P2 - HIGH`, `P3 - DETECTIVE`), interactive SVG Knowledge & Inference Graph, and step-by-step FOL derivation trace.

4. **Built-In Test Cases & Automated Verification:**
   - Includes **6 instructor-ready test scenarios (`TC-01` through `TC-06`)** runnable both in the web UI's **Test Cases** tab and via Python `unittest`.

---

## Quick Start (Zero External Dependencies)

Requires **Python 3.12+** (uses only the Python standard library — no `pip install` needed).

```powershell
cd C:\Users\Admin\.gemini\antigravity\scratch\cyber-krr-threat-detector
python app.py
```

Then open your browser to: **http://127.0.0.1:8080**

### Run Automated Unit & Scenario Tests

```powershell
python -m unittest discover -s tests -v
```

---

## Project Structure

- `app.py` — `ThreadingHTTPServer` web server & REST API (`/api/ontology`, `/api/scenarios`, `/api/analyze`, `/api/prove`, `/api/whatif`, `/api/tests/run`)
- `krr_engine/ontology.py` — TBox/ABox ontology engine, subsumption, inverse/transitive materialization, RDF/Turtle exporter
- `krr_engine/knowledge_base.py` — Cybersecurity domain ontology instances, semantic relations, and 6 test case scenarios (`TC-01`–`TC-06`)
- `krr_engine/rules.py` — Formal Horn & defeasible First-Order Logic rule definitions (`R1-ONTOLOGY` through `R8-VERDICT`)
- `krr_engine/inference.py` — Forward-chaining engine, backward-chaining goal prover, abductive reasoner, and counterfactual simulator
- `static/` — Offline-ready interactive SOC & KRR Web UI (`index.html`, `styles.css`, `app.js`)
- `tests/test_krr_engine.py` — Unit and HTTP API integration tests
