# proofstone

**Engineering roadmaps where every milestone is a proof.**

Most roadmaps hand you a graph of keywords and leave "learned it" undefined. Here every node states
its finishing condition in advance — *You're done when …* — and meeting it leaves an artifact
outside your head: a merged eval, a confirmed break, a green test suite, a fabricated board. Finish
a node and you have evidence, not a feeling.

**→ [proofstone.dev](https://proofstone.dev)** — every roadmap, rendered and cross-linked.

## The series

| Roadmap | For the engineer moving into … |
|---|---|
| [AI Safety Engineer](https://github.com/proofstone/ai-safety-engineer-roadmap) | evals, red-teaming, guardrails, agent security |
| [Distributed Systems Engineer](https://github.com/proofstone/distributed-systems-engineer-roadmap) | consensus, replication, failure detection |
| [Applied Cryptography](https://github.com/proofstone/applied-cryptography-roadmap) | breaking it in Cryptopals and CryptoHack, then shipping it right |

Two more — Robotics Software Engineer and PCB Design — are with practitioner reviewers and stay
private until that review passes.

## Reference implementations

Some milestones ship with runnable code, because "read about SWIM" and "implement SWIM and pass a
deterministic suite" are different claims.

- [swim-lab](https://github.com/proofstone/swim-lab) — the Distributed Systems §4.1 milestone made
  executable: you implement SWIM, a deterministic suite grades it.

## Contributing

The roadmap repositories are the source of truth; [proofstone.dev](https://proofstone.dev) is the
render layer and rebuilds itself when a roadmap changes. Open a pull request on the roadmap your
change belongs to.

A node earns its place by naming a finishing condition someone else can check. If it cannot be
proven, it is not a milestone.
