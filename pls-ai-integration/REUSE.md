# pls-ai-integration — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

To reuse this capsule, a consumer would need to:
1.  **Configure Environment Variables**: Set `PAPERLESS_LLM_BACKEND`, `PAPERLESS_LLM_MODEL`, `PAPERLESS_LLM_ENDPOINT`, `PAPERLESS_LLM_API_KEY`, `PAPERLESS_LLM_ALLOW_INTERNAL_ENDPOINTS`, `PAPERLESS_LLM_EMBEDDING_BACKEND`, `PAPERLESS_LLM_EMBEDDING_MODEL`, and `PAPERLESS_LLM_INDEX_DIR`.
2.  **Replace Django Models**: The capsule heavily relies on `documents.models.Document`, `Note`, `Correspondent`, `DocumentType`, `StoragePath`, `Tag`, `PaperlessTask`, and `django.contrib.auth.models.User`. These would need to be replaced with equivalent models from the consuming application.
3.  **Integrate with a Task Queue**: The `queue_llm_index_update_if_needed` function directly references `documents.tasks.llmindex_index`. This task definition and its integration with a Celery-like task queue would need to be adapted.
4.  **Adapt Permission System**: The use of `documents.permissions.get_objects_for_user_owner_aware` would require adapting to the consuming application's permission and ownership management system.
5.  **Provide `paperless.config.AIConfig`**: The capsule reads its AI configuration from `paperless.config.AIConfig`. An equivalent configuration class providing the same attributes (`llm_backend`, `llm_model`, `llm_endpoint`, `llm_api_key`, `llm_allow_internal_endpoints`, `llm_embedding_backend`, `llm_embedding_model`) would be needed.
6.  **Provide `paperless.network.validate_outbound_http_url`**: An equivalent network validation utility would be required.
7.  **LlamaIndex and FAISS Integration**: The capsule directly uses `llama_index` and `faiss` for vector storage and indexing. These dependencies would need to be installed and potentially configured for the new environment.
8.  **Pydantic**: The `DocumentClassifierSchema` uses `pydantic`. This dependency would need to be installed.

## Required environment variables

- `PAPERLESS_LLM_BACKEND`
- `PAPERLESS_LLM_MODEL`
- `PAPERLESS_LLM_ENDPOINT`
- `PAPERLESS_LLM_API_KEY`
- `PAPERLESS_LLM_ALLOW_INTERNAL_ENDPOINTS`
- `PAPERLESS_LLM_EMBEDDING_BACKEND`
- `PAPERLESS_LLM_EMBEDDING_MODEL`
- `PAPERLESS_LLM_INDEX_DIR`

## Required peer capsules

- `pls-application-platform`
- `pls-document-management`

## Invariants you must not break

- The LLM index (stored in `PAPERLESS_LLM_INDEX_DIR`) must always be consistent with the configured `PAPERLESS_LLM_EMBEDDING_MODEL` and its embedding dimension. A change in the embedding model requires a full index rebuild.
- All outbound HTTP requests made by the `AIClient` to LLM endpoints must be validated by `paperless.network.validate_outbound_http_url` to prevent security vulnerabilities.
- Document classification and chat features must consistently respect user permissions and document ownership, as enforced by `documents.permissions`.
- The `DocumentClassifierSchema` must accurately reflect the expected output structure from the LLM for document classification tasks to ensure correct parsing and application of results.
