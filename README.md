# rag-chatbot

Enterprise RAG chatbot powered by LlamaStack, pgvector, and vLLM. Documents
are uploaded through a Streamlit UI, embedded by the ingestion pipeline, stored
in pgvector, and retrieved at query time to augment LLM responses. Supports both
simple RAG and agent-based workflows via the LlamaStack API.

## The commands

```bash
# Validated Pattern (GitOps / ArgoCD)
quickpat compose spec.yaml

# Quickstart Helm chart (direct install)
quickpat compose spec.yaml --format qs
```

## What's here

| Path | Role |
|---|---|
| `spec.yaml` | Source of truth — edit this, never the generated output |
| `charts/llama-stack/` | LlamaStack AI framework server chart |
| `charts/rag-ui/` | Streamlit chatbot UI chart |
| `vp-out/` | Generated Validated Pattern — ArgoCD target |
| `qs-out/` | Generated Quickstart Helm chart — `helm install` target |

## Architecture

| Block | Type | What it provides |
|---|---|---|
| `platform` | ai-platform-foundation | RHOAI + Serverless + Service Mesh + Data Science Pipelines |
| `gpu` | gpu-compute | NFD + NVIDIA GPU Operator |
| `llm` | model-serving | KServe InferenceService (vLLM, Llama 3.2 3B, tool use enabled) |
| `db` | vector-store | pgvector for document embeddings |
| `docs-storage` | object-storage | MinIO for document staging |
| `ingest` | data-pipeline | Document ingestion pipeline (chunking → embedding → pgvector) |

Custom components (this repo):
- **llama-stack** — AI framework server connecting LLM + vector store, exposing LlamaStack API
- **rag-ui** — Streamlit chatbot UI with document upload and agent workflows

## Upstream

The upstream quickstart is [rh-ai-quickstart/RAG](https://github.com/rh-ai-quickstart/RAG).
Its Helm chart uses shared charts from the `ai-architecture-charts` registry
(pgvector, llm-service, configure-pipeline, ingestion-pipeline, llama-stack, mcp-servers).
The composition spec models these as typed building blocks and generates equivalent
artifacts either as inline templates (QS) or VP infra charts + ArgoCD apps (VP).

## Compiler status

This repo is also a test of the quickpat compiler against a real application.
Known gaps as of July 2026:

| Area | Status | Notes |
|---|---|---|
| DSC (datasciencepipelines: Managed) | ✅ Complete | Correctly enabled for pipeline workloads |
| GPU stack (NFD + ClusterPolicy) | ✅ Complete | mig_strategy: none |
| LLM InferenceService (vLLM + tool use) | ✅ Complete | Minor: `--enable-auto-tool-choice` renders with trailing `=` |
| Vector store (pgvector inline) | ✅ Complete | Functional inline templates; upstream uses shared chart |
| Object storage (MinIO + data connection) | ✅ Complete | |
| Custom charts (llama-stack, rag-ui) | ✅ Complete | Copied from charts/ with real templates |
| ExternalSecrets (HF token, MinIO creds) | ✅ Complete | |
| Data pipeline (ingest block) | ✅ Complete | Tekton Pipeline + Task + CronJob trigger + RBAC. Input resolution from vector_store and object_storage blocks. |
| Bucket initialization (configure-pipeline) | ✅ Complete | bucket-init initContainer on MinIO Deployment — no separate Job or chart needed |
| External chart dependencies | ❌ Not supported | QS generates inline templates; upstream uses shared chart registry |

**Compiler:** [quickpat](https://github.com/atyronesmith/quickpat)
