# Repo Graph Contracts

- Standard Profile: `agent_web_repo_graph_read_standard.v1`
- Surface Kind: `repo_graph_contract_descriptor_collection`
- Collection Action: `agent_web_repo_graph_contracts`
- Detail Query Parameters: `capability_id?, contract_id?, version?`

## Contract Index

### `repo_graph_snapshot.v1`

- Capability: `repo_graph_snapshot`
- Version: `1` / Latest: `1`
- Summary: Stable request/response contract for filtered repository knowledge-graph snapshots.
- HTTP: `GET /v1/lotus/agent-web-repo-graph`
- Descriptor: `/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_snapshot.v1`

### `repo_graph_neighbors.v1`

- Capability: `repo_graph_neighbors`
- Version: `1` / Latest: `1`
- Summary: Stable request/response contract for node-centered repository graph traversal.
- HTTP: `GET /v1/lotus/agent-web-repo-graph-neighbors`
- Descriptor: `/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_neighbors.v1`

### `repo_graph_context.v1`

- Capability: `repo_graph_context`
- Version: `1` / Latest: `1`
- Summary: Stable request/response contract for prompt-ready context compiled from the repository knowledge graph.
- HTTP: `GET /v1/lotus/agent-web-repo-graph-context`
- Descriptor: `/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_context.v1`

## Raw Manifest

{
  "descriptors": [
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
      "capability_id": "repo_graph_snapshot",
      "contract_id": "repo_graph_snapshot.v1",
      "descriptor_transport": {
        "cli": {
          "args": [
            "--contract-id",
            "repo_graph_snapshot.v1"
          ],
          "command": "agent-web-repo-graph-contracts"
        },
        "contract_id": "repo_graph_snapshot.v1",
        "document_id": "repo_graph_contracts",
        "http": {
          "href": "/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_snapshot.v1",
          "method": "GET",
          "path": "/v1/lotus/agent-web-repo-graph-contracts",
          "query_params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "lotus": {
          "action": "agent_web_repo_graph_contracts",
          "params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "rel": "repo_graph_contracts",
        "selector": {
          "capability_id": "repo_graph_snapshot",
          "contract_id": "repo_graph_snapshot.v1",
          "version": 1
        },
        "version": 1
      },
      "kind": "agent_web_repo_graph_contract_descriptor",
      "latest_for_capability": true,
      "latest_version": 1,
      "mode": "read_only",
      "request_schema": {
        "properties": {
          "domain": {
            "type": "string"
          },
          "limit": {
            "minimum": 1,
            "type": "integer"
          },
          "node_type": {
            "type": "string"
          },
          "query": {
            "http_name": "query",
            "type": "string"
          },
          "root": {
            "type": "string"
          }
        },
        "required": [
          "root"
        ],
        "type": "object"
      },
      "response_schema": {
        "properties": {
          "constraints": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "edges": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "kind": {
            "const": "agent_web_repo_graph_snapshot",
            "type": "string"
          },
          "metrics": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "nodes": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "source": {
            "type": "object"
          },
          "stats": {
            "type": "object"
          },
          "summary": {
            "type": "object"
          }
        },
        "required": [
          "kind",
          "source",
          "summary",
          "nodes",
          "edges",
          "stats"
        ],
        "type": "object"
      },
      "selector_examples": {
        "by_capability": {
          "capability_id": "repo_graph_snapshot"
        },
        "by_capability_and_version": {
          "capability_id": "repo_graph_snapshot",
          "version": 1
        },
        "by_contract_id": {
          "contract_id": "repo_graph_snapshot.v1"
        }
      },
      "stability": "stable_subset_v1",
      "standard_profile_id": "agent_web_repo_graph_read_standard.v1",
      "summary": "Stable request/response contract for filtered repository knowledge-graph snapshots.",
      "supported_versions": [
        1
      ],
      "transport": {
        "cli": {
          "command": "agent-web-repo-graph"
        },
        "http": {
          "href": "/v1/lotus/agent-web-repo-graph",
          "method": "GET",
          "path": "/v1/lotus/agent-web-repo-graph",
          "query_params": [
            "root",
            "node_type?",
            "domain?",
            "query?",
            "limit?"
          ]
        },
        "lotus": {
          "action": "agent_web_repo_graph_snapshot",
          "params": [
            "root",
            "node_type?",
            "domain?",
            "query?",
            "limit?"
          ]
        }
      },
      "version": 1
    },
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
      "capability_id": "repo_graph_neighbors",
      "contract_id": "repo_graph_neighbors.v1",
      "descriptor_transport": {
        "cli": {
          "args": [
            "--contract-id",
            "repo_graph_neighbors.v1"
          ],
          "command": "agent-web-repo-graph-contracts"
        },
        "contract_id": "repo_graph_neighbors.v1",
        "document_id": "repo_graph_contracts",
        "http": {
          "href": "/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_neighbors.v1",
          "method": "GET",
          "path": "/v1/lotus/agent-web-repo-graph-contracts",
          "query_params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "lotus": {
          "action": "agent_web_repo_graph_contracts",
          "params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "rel": "repo_graph_contracts",
        "selector": {
          "capability_id": "repo_graph_neighbors",
          "contract_id": "repo_graph_neighbors.v1",
          "version": 1
        },
        "version": 1
      },
      "kind": "agent_web_repo_graph_contract_descriptor",
      "latest_for_capability": true,
      "latest_version": 1,
      "mode": "read_only",
      "request_schema": {
        "properties": {
          "depth": {
            "minimum": 1,
            "type": "integer"
          },
          "limit": {
            "minimum": 1,
            "type": "integer"
          },
          "node_id": {
            "type": "string"
          },
          "relation": {
            "type": "string"
          },
          "root": {
            "type": "string"
          }
        },
        "required": [
          "root",
          "node_id"
        ],
        "type": "object"
      },
      "response_schema": {
        "properties": {
          "edges": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "kind": {
            "const": "agent_web_repo_graph_neighbors",
            "type": "string"
          },
          "neighbors": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "record": {
            "type": "object"
          },
          "source": {
            "type": "object"
          },
          "stats": {
            "type": "object"
          },
          "traversal": {
            "type": "object"
          }
        },
        "required": [
          "kind",
          "source",
          "record",
          "neighbors",
          "edges",
          "stats"
        ],
        "type": "object"
      },
      "selector_examples": {
        "by_capability": {
          "capability_id": "repo_graph_neighbors"
        },
        "by_capability_and_version": {
          "capability_id": "repo_graph_neighbors",
          "version": 1
        },
        "by_contract_id": {
          "contract_id": "repo_graph_neighbors.v1"
        }
      },
      "stability": "stable_subset_v1",
      "standard_profile_id": "agent_web_repo_graph_read_standard.v1",
      "summary": "Stable request/response contract for node-centered repository graph traversal.",
      "supported_versions": [
        1
      ],
      "transport": {
        "cli": {
          "command": "agent-web-repo-graph-neighbors"
        },
        "http": {
          "href": "/v1/lotus/agent-web-repo-graph-neighbors",
          "method": "GET",
          "path": "/v1/lotus/agent-web-repo-graph-neighbors",
          "query_params": [
            "root",
            "node_id",
            "relation?",
            "depth?",
            "limit?"
          ]
        },
        "lotus": {
          "action": "agent_web_repo_graph_neighbors",
          "params": [
            "root",
            "node_id",
            "relation?",
            "depth?",
            "limit?"
          ]
        }
      },
      "version": 1
    },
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
      "capability_id": "repo_graph_context",
      "contract_id": "repo_graph_context.v1",
      "descriptor_transport": {
        "cli": {
          "args": [
            "--contract-id",
            "repo_graph_context.v1"
          ],
          "command": "agent-web-repo-graph-contracts"
        },
        "contract_id": "repo_graph_context.v1",
        "document_id": "repo_graph_contracts",
        "http": {
          "href": "/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_context.v1",
          "method": "GET",
          "path": "/v1/lotus/agent-web-repo-graph-contracts",
          "query_params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "lotus": {
          "action": "agent_web_repo_graph_contracts",
          "params": [
            "capability_id?",
            "contract_id?",
            "version?"
          ]
        },
        "rel": "repo_graph_contracts",
        "selector": {
          "capability_id": "repo_graph_context",
          "contract_id": "repo_graph_context.v1",
          "version": 1
        },
        "version": 1
      },
      "kind": "agent_web_repo_graph_contract_descriptor",
      "latest_for_capability": true,
      "latest_version": 1,
      "mode": "read_only",
      "request_schema": {
        "properties": {
          "concept": {
            "type": "string"
          },
          "root": {
            "type": "string"
          }
        },
        "required": [
          "root",
          "concept"
        ],
        "type": "object"
      },
      "response_schema": {
        "properties": {
          "concept": {
            "type": "string"
          },
          "context": {
            "type": "string"
          },
          "kind": {
            "const": "agent_web_repo_graph_context",
            "type": "string"
          },
          "source": {
            "type": "object"
          },
          "stats": {
            "type": "object"
          }
        },
        "required": [
          "kind",
          "source",
          "concept",
          "context",
          "stats"
        ],
        "type": "object"
      },
      "selector_examples": {
        "by_capability": {
          "capability_id": "repo_graph_context"
        },
        "by_capability_and_version": {
          "capability_id": "repo_graph_context",
          "version": 1
        },
        "by_contract_id": {
          "contract_id": "repo_graph_context.v1"
        }
      },
      "stability": "stable_subset_v1",
      "standard_profile_id": "agent_web_repo_graph_read_standard.v1",
      "summary": "Stable request/response contract for prompt-ready context compiled from the repository knowledge graph.",
      "supported_versions": [
        1
      ],
      "transport": {
        "cli": {
          "command": "agent-web-repo-graph-context"
        },
        "http": {
          "href": "/v1/lotus/agent-web-repo-graph-context",
          "method": "GET",
          "path": "/v1/lotus/agent-web-repo-graph-context",
          "query_params": [
            "root",
            "concept"
          ]
        },
        "lotus": {
          "action": "agent_web_repo_graph_context",
          "params": [
            "root",
            "concept"
          ]
        }
      },
      "version": 1
    }
  ],
  "discovery": {
    "collection_http_path": "/v1/lotus/agent-web-repo-graph-contracts",
    "collection_lotus_action": "agent_web_repo_graph_contracts",
    "detail_query_parameters": [
      "capability_id?",
      "contract_id?",
      "version?"
    ],
    "document_id": "repo_graph_contracts",
    "rel": "repo_graph_contracts",
    "selector_precedence": [
      "contract_id",
      "capability_id+version",
      "capability_id"
    ]
  },
  "federation_surface": {
    "canonical_for_public_federation": true,
    "carrier_document": "agent_web_manifest",
    "operator_companion_surface": "lotus_control_plane_operator_surface",
    "publication_model": "github_published_projection_plus_authenticated_read_api",
    "surface_role": "canonical_public_read_contracts"
  },
  "kind": "agent_web_repo_graph_contract_manifest",
  "selection": {
    "default_behavior": "When capability_id is provided without version, resolve the latest supported contract for that capability.",
    "supports_capability_version_lookup": true,
    "supports_contract_id_lookup": true
  },
  "standard_profile": {
    "consumer_roles": [
      "direct_consumer",
      "proxy_wrapper"
    ],
    "profile_id": "agent_web_repo_graph_read_standard.v1",
    "provider_role": "derived_repo_graph_membrane",
    "provider_runtime": "agent_internet",
    "source_system": "steward_protocol",
    "wrapper_rule": "Proxy servers and wrappers should expose or forward these descriptors rather than inventing parallel repo-graph contracts."
  },
  "stats": {
    "descriptor_count": 3
  },
  "surface_kind": "repo_graph_contract_descriptor_collection",
  "version": 1
}
