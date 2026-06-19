---
skill: design-match-pipeline
domain: intellimatch
trigger: /design-match-pipeline
version: 1.0.0
description: >
  Design or review a complete IntelliMatch matching pipeline — from candidate
  retrieval through scoring, re-ranking, and explanation generation. Produces
  an architecture decision record, component diagram, and API contract.
---

# Skill: Design Match Pipeline

## Invocation
```
/design-match-pipeline <matching domain>
```
Example: `/design-match-pipeline job-to-candidate` or `/design-match-pipeline mentor-to-mentee`

## What This Skill Produces
1. **Pipeline architecture diagram** (text-based, Mermaid format)
2. **Component specifications** — what each stage does, its SLA, and its technology choice
3. **API contract** — the matching request/response schema
4. **Data flow description** — what data moves between each stage
5. **Architecture Decision Record (ADR)** — key decisions and their trade-offs

## Required Context (ask if not provided)
- **Matching domain**: what is being matched to what (e.g., job seeker ↔ job posting)
- **Scale**: approximate number of entities on each side, daily match requests
- **Latency requirement**: real-time (<200ms), near-real-time (<5s), or batch
- **Bilateral vs unilateral**: does both parties' preference matter, or just one?
- **Explainability requirement**: must users see why they were matched?
- **Existing stack**: what databases, message brokers, and ML infrastructure already exist?

## Pipeline Architecture Template

```mermaid
flowchart TD
    A[Match Request\nEntity A ID + Context] --> B

    subgraph RETRIEVAL ["1. Candidate Retrieval (target: <10ms)"]
        B[Vector ANN Search\npgvector / Pinecone\nTop-K = 500 candidates]
        B2[Inverted Index Filter\nSkill/tag exact match]
        B --> B3[Merge & Deduplicate]
        B2 --> B3
    end

    B3 --> C

    subgraph FILTERING ["2. Hard Filter (target: <5ms)"]
        C[Rule Engine\nJSON Logic rules\nHARD_FILTER type only]
        C --> C2[Remaining candidates\ntypically 50-200]
    end

    C2 --> D

    subgraph SCORING ["3. Soft Scoring (target: <30ms)"]
        D[Feature Extraction\nfrom Feature Store]
        D --> E[Scoring Model\nLightGBM / Two-Tower NN\nReturns score 0-1]
        E --> F[Score = model_score × bilateral_factor]
    end

    F --> G

    subgraph RANKING ["4. Re-ranking (target: <10ms)"]
        G[Business Rules\nDiversity injection\nFreshness boost\nSponsored placement]
        G --> H[Final Top-N list\ndefault N=20]
    end

    H --> I

    subgraph EXPLANATION ["5. Explanation (target: <20ms)"]
        I[SHAP Values / Factor Weights\nGenerate human-readable summary]
        I --> J[Response\n{matches: [{id, score, rank, explanation}]}]
    end

    J --> K[Cache result\nRedis, TTL=5min]
    J --> L[Log match event\nKafka topic: match.served]
```

## Component Specifications

### Stage 1: Candidate Retrieval
| Property | Value |
|----------|-------|
| Purpose | Recall — find all plausible candidates (high recall, acceptable precision) |
| Target recall | >95% of eventual top-20 must be in the retrieval set |
| Technology | pgvector (existing Postgres) or Pinecone/Weaviate (managed) |
| Index type | HNSW (best recall/speed trade-off) |
| Top-K | 500 (tune based on filter rejection rate) |
| Latency budget | <10ms P95 |

### Stage 2: Hard Filter
| Property | Value |
|----------|-------|
| Purpose | Eliminate ineligible candidates before expensive ML scoring |
| Rule types | Location proximity, eligibility criteria, availability, legal restrictions |
| Short-circuit | Yes — first failed rule eliminates candidate immediately |
| Latency budget | <5ms for up to 500 candidates |

### Stage 3: Soft Scoring
| Property | Value |
|----------|-------|
| Purpose | Precision — rank remaining candidates by predicted match quality |
| Model | LightGBM (tabular) or Two-Tower NN (embedding-based) |
| Features | Profile similarity, bilateral preference, engagement signals, freshness |
| Output | Float score 0.0-1.0 |
| Latency budget | <30ms P95 for batch scoring of 50-200 candidates |

### Stage 4: Re-ranking
| Property | Value |
|----------|-------|
| Purpose | Apply business rules that override pure ML score |
| Rules | Diversity (MMR algorithm), freshness decay, sponsor boosts, A/B test variants |
| Latency budget | <10ms |

### Stage 5: Explanation
| Property | Value |
|----------|-------|
| Purpose | Transparency — every match must have a human-readable explanation |
| Method | Pre-computed SHAP contributions or factor weight attribution |
| Format | `{ factors: [{ name, label, contribution, direction }], summary: "string" }` |
| Latency budget | <20ms (use pre-computed if real-time is too slow) |

## Matching API Contract

```typescript
// POST /api/v1/matches
interface MatchRequest {
  requestor_id: string;
  context?: {
    location?: { lat: number; lng: number };
    filters?: Record<string, unknown>;
    limit?: number;  // default: 20
  };
}

interface MatchResponse {
  requestor_id: string;
  matches: MatchResult[];
  total_candidates_evaluated: number;
  pipeline_latency_ms: number;
  generated_at: string;  // ISO8601
}

interface MatchResult {
  candidate_id: string;
  rank: number;
  score: number;        // 0.0 - 1.0
  explanation: {
    summary: string;    // "Strong skills match in TypeScript and React"
    factors: MatchFactor[];
  };
}

interface MatchFactor {
  name: string;         // "skills_overlap"
  label: string;        // "Skills Match"
  contribution: number; // contribution to final score, signed
  direction: 'positive' | 'negative' | 'neutral';
}
```
