# Semantic Contracts

- Standard Profile: `agent_web_semantic_read_standard.v1`
- Surface Kind: `semantic_contract_descriptor_collection`
- Collection Action: `agent_web_semantic_contracts`
- Detail Query Parameters: `capability_id?, contract_id?, version?`

## Contract Index

### `semantic_federated_search.v1`

- Capability: `semantic_federated_search`
- Version: `1` / Latest: `1`
- Summary: Stable request/response contract for explainable federated semantic search.
- HTTP: `GET /v1/lotus/agent-web-federated-search`
- Descriptor: `/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_federated_search.v1`

### `semantic_neighbors.v1`

- Capability: `semantic_neighbors`
- Version: `1` / Latest: `1`
- Summary: Stable request/response contract for persisted semantic neighbors of a federated record.
- HTTP: `GET /v1/lotus/agent-web-semantic-neighbors`
- Descriptor: `/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_neighbors.v1`

### `semantic_expand.v1`

- Capability: `semantic_expand`
- Version: `1` / Latest: `1`
- Summary: Stable request/response contract for semantic overlay and WordNet query expansion.
- HTTP: `GET /v1/lotus/agent-web-semantic-expand`
- Descriptor: `/v1/lotus/agent-web-semantic-contracts?contract_id=semantic_expand.v1`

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
      "capability_id": "semantic_federated_search",
      "contract_id": "semantic_federated_search.v1",
      "descriptor_transport": {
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
      "kind": "agent_web_semantic_contract_descriptor",
      "latest_for_capability": true,
      "latest_version": 1,
      "mode": "read_only",
      "request_schema": {
        "properties": {
          "index_path": {
            "type": "string"
          },
          "limit": {
            "minimum": 1,
            "type": "integer"
          },
          "overlay_path": {
            "type": "string"
          },
          "query": {
            "http_name": "q",
            "min_length": 1,
            "type": "string"
          },
          "wordnet_path": {
            "type": "string"
          }
        },
        "required": [
          "query"
        ],
        "type": "object"
      },
      "response_schema": {
        "properties": {
          "kind": {
            "const": "agent_web_federated_search_results",
            "type": "string"
          },
          "matched_semantic_bridges": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "query": {
            "type": "string"
          },
          "query_interpretation": {
            "type": "object"
          },
          "results": {
            "items": {
              "properties": {
                "href": {
                  "type": "string"
                },
                "kind": {
                  "type": "string"
                },
                "matched_terms": {
                  "items": {
                    "type": "string"
                  },
                  "type": "array"
                },
                "record_id": {
                  "type": "string"
                },
                "score": {
                  "type": "number"
                },
                "source_city_id": {
                  "type": "string"
                },
                "source_repo": {
                  "type": "string"
                },
                "summary": {
                  "type": "string"
                },
                "title": {
                  "type": "string"
                },
                "why_matched": {
                  "properties": {
                    "direct_term_matches": {
                      "items": {
                        "type": "string"
                      },
                      "type": "array"
                    },
                    "expanded_term_matches": {
                      "items": {
                        "type": "object"
                      },
                      "type": "array"
                    },
                    "semantic_bridge_matches": {
                      "items": {
                        "type": "object"
                      },
                      "type": "array"
                    },
                    "semantic_neighbor_count": {
                      "type": "integer"
                    },
                    "top_semantic_neighbors": {
                      "items": {
                        "type": "object"
                      },
                      "type": "array"
                    }
                  },
                  "type": "object"
                }
              },
              "required": [
                "record_id",
                "kind",
                "title",
                "source_city_id",
                "href",
                "score",
                "why_matched"
              ],
              "type": "object"
            },
            "type": "array"
          },
          "semantic_extensions": {
            "type": "object"
          },
          "stats": {
            "type": "object"
          },
          "wordnet_bridge": {
            "type": "object"
          }
        },
        "required": [
          "kind",
          "query",
          "results",
          "query_interpretation",
          "stats"
        ],
        "type": "object"
      },
      "selector_examples": {
        "by_capability": {
          "capability_id": "semantic_federated_search"
        },
        "by_capability_and_version": {
          "capability_id": "semantic_federated_search",
          "version": 1
        },
        "by_contract_id": {
          "contract_id": "semantic_federated_search.v1"
        }
      },
      "stability": "stable_subset_v1",
      "standard_profile_id": "agent_web_semantic_read_standard.v1",
      "summary": "Stable request/response contract for explainable federated semantic search.",
      "supported_versions": [
        1
      ],
      "transport": {
        "cli": {
          "command": "agent-web-federated-search"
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
      "capability_id": "semantic_neighbors",
      "contract_id": "semantic_neighbors.v1",
      "descriptor_transport": {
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
      "kind": "agent_web_semantic_contract_descriptor",
      "latest_for_capability": true,
      "latest_version": 1,
      "mode": "read_only",
      "request_schema": {
        "properties": {
          "index_path": {
            "type": "string"
          },
          "limit": {
            "minimum": 1,
            "type": "integer"
          },
          "record_id": {
            "min_length": 1,
            "type": "string"
          }
        },
        "required": [
          "record_id"
        ],
        "type": "object"
      },
      "response_schema": {
        "properties": {
          "kind": {
            "const": "agent_web_semantic_neighbors",
            "type": "string"
          },
          "neighbors": {
            "items": {
              "properties": {
                "bridge_ids": {
                  "items": {
                    "type": "string"
                  },
                  "type": "array"
                },
                "href": {
                  "type": "string"
                },
                "kind": {
                  "type": "string"
                },
                "reason_kinds": {
                  "items": {
                    "type": "string"
                  },
                  "type": "array"
                },
                "record_id": {
                  "type": "string"
                },
                "score": {
                  "type": "number"
                },
                "shared_terms": {
                  "items": {
                    "type": "string"
                  },
                  "type": "array"
                },
                "source_city_id": {
                  "type": "string"
                },
                "title": {
                  "type": "string"
                },
                "wordnet_score": {
                  "type": "number"
                }
              },
              "required": [
                "record_id",
                "kind",
                "title",
                "source_city_id",
                "href",
                "score",
                "reason_kinds"
              ],
              "type": "object"
            },
            "type": "array"
          },
          "record": {
            "properties": {
              "href": {
                "type": "string"
              },
              "kind": {
                "type": "string"
              },
              "record_id": {
                "type": "string"
              },
              "source_city_id": {
                "type": "string"
              },
              "title": {
                "type": "string"
              }
            },
            "required": [
              "record_id",
              "kind",
              "title",
              "source_city_id",
              "href"
            ],
            "type": "object"
          },
          "stats": {
            "type": "object"
          }
        },
        "required": [
          "kind",
          "record",
          "neighbors",
          "stats"
        ],
        "type": "object"
      },
      "selector_examples": {
        "by_capability": {
          "capability_id": "semantic_neighbors"
        },
        "by_capability_and_version": {
          "capability_id": "semantic_neighbors",
          "version": 1
        },
        "by_contract_id": {
          "contract_id": "semantic_neighbors.v1"
        }
      },
      "stability": "stable_subset_v1",
      "standard_profile_id": "agent_web_semantic_read_standard.v1",
      "summary": "Stable request/response contract for persisted semantic neighbors of a federated record.",
      "supported_versions": [
        1
      ],
      "transport": {
        "cli": {
          "command": "agent-web-semantic-neighbors"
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
      "capability_id": "semantic_expand",
      "contract_id": "semantic_expand.v1",
      "descriptor_transport": {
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
      "kind": "agent_web_semantic_contract_descriptor",
      "latest_for_capability": true,
      "latest_version": 1,
      "mode": "read_only",
      "request_schema": {
        "properties": {
          "overlay_path": {
            "type": "string"
          },
          "query": {
            "http_name": "q",
            "min_length": 1,
            "type": "string"
          },
          "wordnet_path": {
            "type": "string"
          }
        },
        "required": [
          "query"
        ],
        "type": "object"
      },
      "response_schema": {
        "properties": {
          "expanded_terms": {
            "items": {
              "type": "string"
            },
            "type": "array"
          },
          "input_terms": {
            "items": {
              "type": "string"
            },
            "type": "array"
          },
          "kind": {
            "const": "agent_web_semantic_expansion",
            "type": "string"
          },
          "matched_bridges": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "raw_query": {
            "type": "string"
          },
          "stats": {
            "type": "object"
          },
          "weighted_expanded_terms": {
            "items": {
              "type": "object"
            },
            "type": "array"
          },
          "wordnet_bridge": {
            "type": "object"
          }
        },
        "required": [
          "kind",
          "raw_query",
          "input_terms",
          "expanded_terms",
          "weighted_expanded_terms",
          "stats"
        ],
        "type": "object"
      },
      "selector_examples": {
        "by_capability": {
          "capability_id": "semantic_expand"
        },
        "by_capability_and_version": {
          "capability_id": "semantic_expand",
          "version": 1
        },
        "by_contract_id": {
          "contract_id": "semantic_expand.v1"
        }
      },
      "stability": "stable_subset_v1",
      "standard_profile_id": "agent_web_semantic_read_standard.v1",
      "summary": "Stable request/response contract for semantic overlay and WordNet query expansion.",
      "supported_versions": [
        1
      ],
      "transport": {
        "cli": {
          "command": "agent-web-semantic-expand"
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
        }
      },
      "version": 1
    }
  ],
  "discovery": {
    "collection_http_path": "/v1/lotus/agent-web-semantic-contracts",
    "collection_lotus_action": "agent_web_semantic_contracts",
    "detail_query_parameters": [
      "capability_id?",
      "contract_id?",
      "version?"
    ],
    "document_id": "semantic_contracts",
    "rel": "semantic_contracts",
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
  "kind": "agent_web_semantic_contract_manifest",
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
    "profile_id": "agent_web_semantic_read_standard.v1",
    "provider_role": "derived_semantic_membrane",
    "provider_runtime": "agent_internet",
    "source_system": "agent_city",
    "wrapper_rule": "Proxy servers and wrappers should expose or forward these descriptors rather than inventing parallel semantic contracts."
  },
  "stats": {
    "descriptor_count": 3
  },
  "surface_kind": "semantic_contract_descriptor_collection",
  "version": 1
}
