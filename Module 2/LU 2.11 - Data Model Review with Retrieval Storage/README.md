
## Retrieval-Model Decisions

### Decision 1: Embedding Storage

Spec said: Each incident's text must be divided into chunks, with each chunk having a 1,536-dimensional embedding.

Schema decided: Store embeddings using `vector(1536) NOT NULL` in the `incident_chunks` table.

Reason: pgvector supports vector similarity searches. Storing one vector per chunk allows the system to retrieve relevant passages instead of treating an entire incident as one result.

### Decision 2: ON DELETE Behaviour

Spec said: Every chunk must belong to an authoritative incident.

Schema decided: Use `incident_id BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`.

Reason: When an incident is deleted, its derived chunks should also be deleted. This prevents orphaned vectors.

### Decision 3: Filter Metadata

Spec said: Similarity searches must support filtering by team and severity.

Schema decided: Add `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL` to `incident_chunks`.

Reason: These denormalised columns allow hybrid retrieval using similarity and relational filters without joining the incidents table for every search.

## Rejected Shape

### Shape: Single Embedding Column on Incidents

What it was: Adding one embedding column directly to the incidents table.

Why rejected: Incident descriptions can contain multiple paragraphs and need to be divided into smaller chunks.

What would break: A single embedding cannot preserve chunk-level retrieval granularity. The system would struggle to retrieve the specific passage relevant to a query instead of representing the entire incident as one vector.
