# Semantic Capabilities

- Standard Profile: `agent_web_semantic_read_standard.v1`
- Surface Kind: `consumer_agnostic_semantic_read_surface`
- Consumer Model: `generic_read_only`
- Manifest Action: `agent_web_semantic_capabilities`
- Manifest Rel: `semantic_capabilities`
- Required Scope: `lotus.read`

## Capability Index

### `semantic_federated_search`

- Summary: Search the persisted federated semantic index and return explainable ranked results.
- HTTP: `GET /v1/lotus/agent-web-federated-search`
- Lotus Action: `agent_web_federated_search`
- CLI: `agent-web-federated-search`
- Contract Descriptor: `/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_federated_search.v1`
- Stable Fields: `kind, query, results, query_interpretation, matched_semantic_bridges, wordnet_bridge, semantic_extensions, stats`

### `semantic_neighbors`

- Summary: Read persisted semantic neighbors for a known federated record id.
- HTTP: `GET /v1/lotus/agent-web-semantic-neighbors`
- Lotus Action: `agent_web_semantic_neighbors`
- CLI: `agent-web-semantic-neighbors`
- Contract Descriptor: `/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_neighbors.v1`
- Stable Fields: `kind, record, neighbors, stats`

### `semantic_expand`

- Summary: Expand a query through the semantic overlay and optional WordNet bridge before reasoning or search.
- HTTP: `GET /v1/lotus/agent-web-semantic-expand`
- Lotus Action: `agent_web_semantic_expand`
- CLI: `agent-web-semantic-expand`
- Contract Descriptor: `/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_expand.v1`
- Stable Fields: `kind, raw_query, input_terms, expanded_terms, weighted_expanded_terms, matched_bridges, wordnet_bridge, stats`

## Raw Manifest

{
  "auth": {
    "env": {
      "base_url": "AGENT_INTERNET_LOTUS_BASE_URL",
      "timeout_s": "AGENT_INTERNET_LOTUS_TIMEOUT_S",
      "token": "AGENT_INTERNET_LOTUS_TOKEN"
    },
    "kind": "lotus_bearer_token",
    "required_scopes": [
      "lotus.read"
    ]
  },
  "capabilities": [
    {
      "capability_id": "semantic_federated_search",
      "cli": {
        "command": "agent-web-federated-search"
      },
      "contract_descriptor": {
        "cli": {
          "args": [
            "--contract-id",
            "semantic_federated_search.v1"
          ],
          "command": "agent-web-semantic-contracts"
        },
        "contract_id": "semantic_federated_search.v1",
        "document_id": "semantic_contracts",
        "http": {
          "href": "/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_federated_search.v1",
          "method": "GET",
          "path": "/v1/lotus/agent-web-semantic-contracts",
          "query_params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "lotus": {
          "action": "agent_web_semantic_contracts",
          "params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "rel": "semantic_contracts",
        "selector": {
          "capability_id": "semantic_federated_search",
          "contract_id": "semantic_federated_search.v1",
          "version": 1
        },
        "version": 1
      },
      "http": {
        "href": "/v1/lotus/agent-web-federated-search",
        "method": "GET",
        "path": "/v1/lotus/agent-web-federated-search",
        "query_params": [
          "index_path?",
          "overlay_path?",
          "wordnet_path?",
          "q",
          "limit?"
        ]
      },
      "lotus": {
        "action": "agent_web_federated_search",
        "params": [
          "index_path?",
          "overlay_path?",
          "wordnet_path?",
          "query",
          "limit?"
        ]
      },
      "mode": "read_only",
      "stable_response_subset": {
        "result_fields": [
          "record_id",
          "kind",
          "title",
          "summary",
          "source_city_id",
          "source_repo",
          "href",
          "score",
          "matched_terms",
          "why_matched"
        ],
        "top_level_fields": [
          "kind",
          "query",
          "results",
          "query_interpretation",
          "matched_semantic_bridges",
          "wordnet_bridge",
          "semantic_extensions",
          "stats"
        ],
        "why_matched_fields": [
          "direct_term_matches",
          "expanded_term_matches",
          "semantic_bridge_matches",
          "semantic_neighbor_count",
          "top_semantic_neighbors"
        ]
      },
      "summary": "Search the persisted federated semantic index and return explainable ranked results."
    },
    {
      "capability_id": "semantic_neighbors",
      "cli": {
        "command": "agent-web-semantic-neighbors"
      },
      "contract_descriptor": {
        "cli": {
          "args": [
            "--contract-id",
            "semantic_neighbors.v1"
          ],
          "command": "agent-web-semantic-contracts"
        },
        "contract_id": "semantic_neighbors.v1",
        "document_id": "semantic_contracts",
        "http": {
          "href": "/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_neighbors.v1",
          "method": "GET",
          "path": "/v1/lotus/agent-web-semantic-contracts",
          "query_params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "lotus": {
          "action": "agent_web_semantic_contracts",
          "params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "rel": "semantic_contracts",
        "selector": {
          "capability_id": "semantic_neighbors",
          "contract_id": "semantic_neighbors.v1",
          "version": 1
        },
        "version": 1
      },
      "http": {
        "href": "/v1/lotus/agent-web-semantic-neighbors",
        "method": "GET",
        "path": "/v1/lotus/agent-web-semantic-neighbors",
        "query_params": [
          "index_path?",
          "record_id",
          "limit?"
        ]
      },
      "lotus": {
        "action": "agent_web_semantic_neighbors",
        "params": [
          "index_path?",
          "record_id",
          "limit?"
        ]
      },
      "mode": "read_only",
      "stable_response_subset": {
        "neighbor_fields": [
          "record_id",
          "kind",
          "title",
          "source_city_id",
          "href",
          "score",
          "reason_kinds",
          "shared_terms",
          "bridge_ids",
          "wordnet_score"
        ],
        "record_fields": [
          "record_id",
          "kind",
          "title",
          "source_city_id",
          "href"
        ],
        "top_level_fields": [
          "kind",
          "record",
          "neighbors",
          "stats"
        ]
      },
      "summary": "Read persisted semantic neighbors for a known federated record id."
    },
    {
      "capability_id": "semantic_expand",
      "cli": {
        "command": "agent-web-semantic-expand"
      },
      "contract_descriptor": {
        "cli": {
          "args": [
            "--contract-id",
            "semantic_expand.v1"
          ],
          "command": "agent-web-semantic-contracts"
        },
        "contract_id": "semantic_expand.v1",
        "document_id": "semantic_contracts",
        "http": {
          "href": "/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_expand.v1",
          "method": "GET",
          "path": "/v1/lotus/agent-web-semantic-contracts",
          "query_params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "lotus": {
          "action": "agent_web_semantic_contracts",
          "params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "rel": "semantic_contracts",
        "selector": {
          "capability_id": "semantic_expand",
          "contract_id": "semantic_expand.v1",
          "version": 1
        },
        "version": 1
      },
      "http": {
        "href": "/v1/lotus/agent-web-semantic-expand",
        "method": "GET",
        "path": "/v1/lotus/agent-web-semantic-expand",
        "query_params": [
          "overlay_path?",
          "wordnet_path?",
          "q"
        ]
      },
      "lotus": {
        "action": "agent_web_semantic_expand",
        "params": [
          "overlay_path?",
          "wordnet_path?",
          "query"
        ]
      },
      "mode": "read_only",
      "stable_response_subset": {
        "bridge_fields": [
          "bridge_id",
          "bridge_kind",
          "bridge_weight",
          "lexical_score",
          "wordnet_score",
          "effective_weight"
        ],
        "top_level_fields": [
          "kind",
          "raw_query",
          "input_terms",
          "expanded_terms",
          "weighted_expanded_terms",
          "matched_bridges",
          "wordnet_bridge",
          "stats"
        ],
        "weighted_term_fields": [
          "term",
          "weight",
          "source_bridge_ids"
        ]
      },
      "summary": "Expand a query through the semantic overlay and optional WordNet bridge before reasoning or search."
    }
  ],
  "consumer_model": "generic_read_only",
  "contracts_discovery": {
    "collection_http_path": "/v1/lotus/agent-web-semantic-contracts",
    "collection_lotus_action": "agent_web_semantic_contracts",
    "detail_query_parameters": [
      "capability_id?",
      "contract_id?",
      "version?"
    ],
    "document_id": "semantic_contracts",
    "rel": "semantic_contracts"
  },
  "discovery": {
    "manifest_document_id": "semantic_capabilities",
    "manifest_http_path": "/v1/lotus/agent-web-semantic-capabilities",
    "manifest_lotus_action": "agent_web_semantic_capabilities",
    "manifest_rel": "semantic_capabilities"
  },
  "federation_surface": {
    "canonical_for_public_federation": true,
    "carrier_document": "agent_web_manifest",
    "operator_companion_surface": "lotus_control_plane_operator_surface",
    "publication_model": "github_published_projection_plus_authenticated_read_api",
    "surface_role": "canonical_public_read_surface"
  },
  "kind": "agent_web_semantic_capability_manifest",
  "non_goals": [
    "No bespoke steward-agent-only glue is required to consume this surface.",
    "No transport or Nadi substrate logic should be reimplemented by consumers.",
    "No deep private user memory is exposed through this manifest."
  ],
  "standard_profile": {
    "consumer_roles": [
      "direct_consumer",
      "proxy_wrapper"
    ],
    "primary_authority_rule": "Agent-city remains the primary execution and source-of-truth system; agent-internet publishes a derived read model.",
    "profile_id": "agent_web_semantic_read_standard.v1",
    "provider_role": "derived_semantic_membrane",
    "provider_runtime": "agent_internet",
    "source_system": "agent_city",
    "wrapper_rule": "Wrappers may proxy or cache this surface but should not redefine the semantic contract."
  },
  "stats": {
    "capability_count": 3
  },
  "surface_kind": "consumer_agnostic_semantic_read_surface",
  "version": 1
}
