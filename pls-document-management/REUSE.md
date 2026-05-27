# pls-document-management — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

To reuse this capsule, a consumer would need to:
1.  **Configure Django Settings**: Replace or define `settings.AUDIT_LOG_ENABLED`, `settings.NLTK_LANGUAGE`, `settings.NLTK_ENABLED`, `settings.MODEL_FILE` (path to classifier model), `settings.CACHALOT_TIMEOUT`, `settings.FILENAME_FORMAT`, `settings.NUMBER_OF_SUGGESTED_DATES`.
2.  **Barcode Configuration**: Adjust `paperless.config.BarcodeConfig` values (e.g., `barcode_enable_tiff_support`, `barcode_enable_asn`, `barcodes_enabled`, `barcode_enable_tag`, `barcode_string`, `barcode_asn_prefix`, `barcode_tag_mapping`) to match desired barcode processing rules.
3.  **Search Backend Integration**: Provide an implementation for `documents.search.get_backend()` that integrates with a chosen search solution (e.g., Elasticsearch, Solr, MeiliSearch).
4.  **LLM Integration**: If `add_or_update_document_in_llm_index` is used, ensure the `pls-ai-integration` capsule or an equivalent LLM indexing service is correctly configured and accessible.
5.  **Caching Backend**: Ensure a Django cache backend is configured for `caches['read-cache']` and that cache keys like `CLASSIFIER_VERSION_KEY`, `CLASSIFIER_HASH_KEY`, `CLASSIFIER_MODIFIED_KEY`, and `get_thumbnail_modified_key` are managed appropriately.
6.  **External Libraries**: Ensure `pdf2image`, `pikepdf`, `Pillow`, `regex`, `numpy`, and `NLTK` (if enabled) are installed and configured in the deployment environment.

## Required environment variables

- `AUDIT_LOG_ENABLED`
- `NLTK_LANGUAGE`
- `NLTK_ENABLED`
- `MODEL_FILE`
- `CACHALOT_TIMEOUT`
- `FILENAME_FORMAT`
- `NUMBER_OF_SUGGESTED_DATES`
- `barcode_enable_tiff_support`
- `barcode_enable_asn`
- `barcodes_enabled`
- `barcode_enable_tag`
- `barcode_string`
- `barcode_asn_prefix`
- `barcode_tag_mapping`

## Required peer capsules

- `pls-application-platform`
- `pls-ai-integration`
- `pls-i18n`

## Invariants you must not break

- Every `Document` must have a valid `checksum` corresponding to its `source_path`.
- If an archived version exists, its `archive_checksum` must be valid and correspond to `archive_path`.
- Archive Serial Numbers (`archive_serial_number`) must be unique across all documents if assigned.
- The `DocumentClassifier` model file (`settings.MODEL_FILE`) must be consistent with its `FORMAT_VERSION` and HMAC signature to ensure reliable classification.
- Document versions (`root_document_id`) must maintain a consistent lineage, with `get_latest_version_for_root` always returning the most recent version.
- Document files (original and archive) must exist at their specified `source_path` and `archive_path` respectively.
- All registered parsers must be available at runtime, as checked by `parser_check`.
