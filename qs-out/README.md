# rag-chatbot

Enterprise RAG chatbot using LlamaStack agents, pgvector, and vLLM. Supports document upload, embedding, retrieval, and agent-based workflows.

## Prerequisites

Install these on your cluster before deploying:

- OpenShift AI operator installed (channel: fast)
- OpenShift Serverless operator installed
- Red Hat OpenShift Service Mesh operator installed
- DataScienceCluster configured with: kserve, dashboard, datasciencepipelines
- NVIDIA GPU Operator installed (channel: v24.9)
- Node Feature Discovery operator installed
- ClusterPolicy configured (mig_strategy: none)
- GPU node(s) available with nvidia.com/gpu resource

## Install

**Option A — values.yaml secrets** (CI / automated):

```bash
helm install rag-chatbot ./chart \
  --set secrets.vllmApiKey=<your-key> \
  --set secrets.minioAccessKey=admin \
  --set secrets.minioSecretKey=adminpassword \
  -n rag-chatbot --create-namespace
```

**Option B — create secrets out-of-band** (interactive / production):

```bash
oc new-project rag-chatbot
./scripts/create-secrets.sh
helm install rag-chatbot ./chart -n rag-chatbot
```

## Regenerate

This chart is generated from `spec.yaml` by quickpat:

```bash
quickpat compose spec.yaml --format qs
```
