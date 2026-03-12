# Repo Graph Capabilities

- Standard Profile: `agent_web_repo_graph_read_standard.v1`
- Surface Kind: `consumer_agnostic_repo_graph_read_surface`
- Consumer Model: `generic_read_only`
- Manifest Action: `agent_web_repo_graph_capabilities`
- Required Scope: `lotus.read`

## Capability Index

### `repo_graph_snapshot`

- Summary: Read a filtered snapshot of the published repository knowledge graph.
- HTTP: `GET /v1/lotus/agent-web-repo-graph`
- Lotus Action: `agent_web_repo_graph_snapshot`
- CLI: `agent-web-repo-graph`
- Contract Descriptor: `/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_snapshot.v1`

### `repo_graph_neighbors`

- Summary: Traverse local repository graph neighbors from a node id.
- HTTP: `GET /v1/lotus/agent-web-repo-graph-neighbors`
- Lotus Action: `agent_web_repo_graph_neighbors`
- CLI: `agent-web-repo-graph-neighbors`
- Contract Descriptor: `/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_neighbors.v1`

### `repo_graph_context`

- Summary: Compile prompt-ready context from the local repository knowledge graph for a concept.
- HTTP: `GET /v1/lotus/agent-web-repo-graph-context`
- Lotus Action: `agent_web_repo_graph_context`
- CLI: `agent-web-repo-graph-context`
- Contract Descriptor: `/v1/lotus/agent-web-repo-graph-contracts?contract_id=repo_graph_context.v1`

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
      "capability_id": "repo_graph_snapshot",
      "cli": {
        "command": "agent-web-repo-graph"
      },
      "contract_descriptor": {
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
      },
      "mode": "read_only",
      "stable_response_subset": {
        "edge_fields": [
          "source_id",
          "target_id",
          "relation",
          "weight",
          "properties"
        ],
        "node_fields": [
          "node_id",
          "type",
          "name",
          "domain",
          "description",
          "properties"
        ],
        "top_level_fields": [
          "kind",
          "source",
          "selector",
          "summary",
          "nodes",
          "edges",
          "metrics",
          "constraints",
          "stats"
        ]
      },
      "summary": "Read a filtered snapshot of the published repository knowledge graph."
    },
    {
      "capability_id": "repo_graph_neighbors",
      "cli": {
        "command": "agent-web-repo-graph-neighbors"
      },
      "contract_descriptor": {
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
      },
      "mode": "read_only",
      "stable_response_subset": {
        "neighbor_fields": [
          "node_id",
          "type",
          "name",
          "domain",
          "description",
          "properties"
        ],
        "record_fields": [
          "node_id",
          "type",
          "name",
          "domain"
        ],
        "top_level_fields": [
          "kind",
          "source",
          "record",
          "neighbors",
          "edges",
          "traversal",
          "stats"
        ]
      },
      "summary": "Traverse local repository graph neighbors from a node id."
    },
    {
      "capability_id": "repo_graph_context",
      "cli": {
        "command": "agent-web-repo-graph-context"
      },
      "contract_descriptor": {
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
      },
      "mode": "read_only",
      "stable_response_subset": {
        "top_level_fields": [
          "kind",
          "source",
          "concept",
          "context",
          "stats"
        ]
      },
      "summary": "Compile prompt-ready context from the local repository knowledge graph for a concept."
    }
  ],
  "consumer_model": "generic_read_only",
  "contracts_discovery": {
    "collection_http_path": "/v1/lotus/agent-web-repo-graph-contracts",
    "collection_lotus_action": "agent_web_repo_graph_contracts",
    "detail_query_parameters": [
      "capability_id?",
      "contract_id?",
      "version?"
    ],
    "document_id": "repo_graph_contracts",
    "rel": "repo_graph_contracts"
  },
  "discovery": {
    "manifest_document_id": "repo_graph_capabilities",
    "manifest_http_path": "/v1/lotus/agent-web-repo-graph-capabilities",
    "manifest_lotus_action": "agent_web_repo_graph_capabilities",
    "manifest_rel": "repo_graph_capabilities"
  },
  "federation_surface": {
    "canonical_for_public_federation": true,
    "carrier_document": "agent_web_manifest",
    "operator_companion_surface": "lotus_control_plane_operator_surface",
    "publication_model": "github_published_projection_plus_authenticated_read_api",
    "surface_role": "canonical_public_read_surface"
  },
  "kind": "agent_web_repo_graph_capability_manifest",
  "non_goals": [
    "No new repository ontology is introduced here; this surface reuses the underlying graph substrate.",
    "No mutable graph database is exposed through this read surface.",
    "No claim is made that every repository already supports this surface; the initial target is steward-protocol."
  ],
  "standard_profile": {
    "consumer_roles": [
      "direct_consumer",
      "proxy_wrapper"
    ],
    "initial_repo_targets": [
      "steward-protocol"
    ],
    "primary_authority_rule": "The source repository and its native knowledge graph remain the primary authority; agent-internet only publishes a derived read surface.",
    "profile_id": "agent_web_repo_graph_read_standard.v1",
    "provider_role": "derived_repo_graph_membrane",
    "provider_runtime": "agent_internet",
    "source_system": "steward_protocol",
    "wrapper_rule": "Wrappers may proxy or cache this surface but should not redefine the underlying repo-graph contract."
  },
  "stats": {
    "capability_count": 3
  },
  "surface_kind": "consumer_agnostic_repo_graph_read_surface",
  "version": 1
}
