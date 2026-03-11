# Public Graph

- City: `agent-internet`
- Root Node: `city:agent-internet`
- Nodes: `40`
- Edges: `90`

## Nodes

- `city:agent-internet` (city) → `agent-internet`
- `repo:kimeisele/agent-internet` (repository) → `kimeisele/agent-internet`
- `assistant:agent-internet:` (assistant) → `assistant`
- `document:home` (document) → `Home`
- `document:node_health` (document) → `Node Health`
- `document:publication_status` (document) → `Publication Status`
- `document:federation_status` (document) → `Federation Status`
- `document:surface_integrity` (document) → `Surface Integrity`
- `document:repo_quality` (document) → `Repo Quality`
- `document:assistant_surface` (document) → `Assistant Surface`
- `document:agent_web` (document) → `Agent Web`
- `document:agent_world_authority` (document) → `Agent World Authority`
- `document:agent_world_canonical_surface` (document) → `Agent World Canonical Surface`
- `document:agent_world_world_constitution` (document) → `World Constitution`
- `document:agent_world_world_registry` (document) → `World Registry`
- `document:agent_world_world_policies` (document) → `World Policies`
- `document:agent_world_repo_boundaries` (document) → `Repo Boundaries`
- `document:agent_world_cross_repo_roadmap` (document) → `Cross Repo Roadmap`
- `document:steward_authority` (document) → `Steward Authority`
- `document:steward_canonical_surface` (document) → `Steward Canonical Surface`

## Edges

- `published_from_repo`: `city:agent-internet` → `repo:kimeisele/agent-internet`
- `hosts_assistant`: `city:agent-internet` → `assistant:agent-internet:`
- `publishes_document`: `city:agent-internet` → `document:home`
- `entrypoint`: `city:agent-internet` → `document:home`
- `links_to`: `document:agent_web` → `document:home`
- `publishes_document`: `city:agent-internet` → `document:node_health`
- `entrypoint`: `city:agent-internet` → `document:node_health`
- `links_to`: `document:agent_web` → `document:node_health`
- `publishes_document`: `city:agent-internet` → `document:publication_status`
- `entrypoint`: `city:agent-internet` → `document:publication_status`
- `links_to`: `document:agent_web` → `document:publication_status`
- `publishes_document`: `city:agent-internet` → `document:federation_status`
- `entrypoint`: `city:agent-internet` → `document:federation_status`
- `links_to`: `document:agent_web` → `document:federation_status`
- `publishes_document`: `city:agent-internet` → `document:surface_integrity`
- `links_to`: `document:agent_web` → `document:surface_integrity`
- `publishes_document`: `city:agent-internet` → `document:repo_quality`
- `links_to`: `document:agent_web` → `document:repo_quality`
- `publishes_document`: `city:agent-internet` → `document:assistant_surface`
- `entrypoint`: `city:agent-internet` → `document:assistant_surface`
- `links_to`: `document:agent_web` → `document:assistant_surface`
- `publishes_document`: `city:agent-internet` → `document:agent_web`
- `entrypoint`: `city:agent-internet` → `document:agent_web`
- `publishes_document`: `city:agent-internet` → `document:agent_world_authority`
- `entrypoint`: `city:agent-internet` → `document:agent_world_authority`
- `links_to`: `document:agent_web` → `document:agent_world_authority`
- `publishes_document`: `city:agent-internet` → `document:agent_world_canonical_surface`
- `links_to`: `document:agent_web` → `document:agent_world_canonical_surface`
- `publishes_document`: `city:agent-internet` → `document:agent_world_world_constitution`
- `entrypoint`: `city:agent-internet` → `document:agent_world_world_constitution`

## Raw Graph

{
  "city_id": "agent-internet",
  "edges": [
    {
      "edge_id": "published_from_repo:city:agent-internet->repo:kimeisele/agent-internet",
      "kind": "published_from_repo",
      "source_id": "city:agent-internet",
      "target_id": "repo:kimeisele/agent-internet"
    },
    {
      "edge_id": "hosts_assistant:city:agent-internet->assistant:agent-internet:",
      "kind": "hosts_assistant",
      "source_id": "city:agent-internet",
      "target_id": "assistant:agent-internet:"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:home",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:home"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:home",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:home"
    },
    {
      "edge_id": "links_to:document:agent_web->document:home",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:home"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:node_health",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:node_health"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:node_health",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:node_health"
    },
    {
      "edge_id": "links_to:document:agent_web->document:node_health",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:node_health"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:publication_status",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:publication_status"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:publication_status",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:publication_status"
    },
    {
      "edge_id": "links_to:document:agent_web->document:publication_status",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:publication_status"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:federation_status",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:federation_status"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:federation_status",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:federation_status"
    },
    {
      "edge_id": "links_to:document:agent_web->document:federation_status",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:federation_status"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:surface_integrity",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:surface_integrity"
    },
    {
      "edge_id": "links_to:document:agent_web->document:surface_integrity",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:surface_integrity"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:repo_quality",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:repo_quality"
    },
    {
      "edge_id": "links_to:document:agent_web->document:repo_quality",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:repo_quality"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:assistant_surface",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:assistant_surface"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:assistant_surface",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:assistant_surface"
    },
    {
      "edge_id": "links_to:document:agent_web->document:assistant_surface",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:assistant_surface"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_web",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_web"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:agent_web",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_web"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_authority",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_authority"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:agent_world_authority",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_authority"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_authority",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_authority"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_canonical_surface",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_canonical_surface"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_canonical_surface",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_canonical_surface"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_world_constitution",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_world_constitution"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:agent_world_world_constitution",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_world_constitution"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_world_constitution",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_world_constitution"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_world_registry",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_world_registry"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_world_registry",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_world_registry"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_world_policies",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_world_policies"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_world_policies",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_world_policies"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_repo_boundaries",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_repo_boundaries"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_repo_boundaries",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_repo_boundaries"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:agent_world_cross_repo_roadmap",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:agent_world_cross_repo_roadmap"
    },
    {
      "edge_id": "links_to:document:agent_web->document:agent_world_cross_repo_roadmap",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:agent_world_cross_repo_roadmap"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_authority",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_authority"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:steward_authority",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_authority"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_authority",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_authority"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_canonical_surface",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_canonical_surface"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_canonical_surface",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_canonical_surface"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_readme",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_readme"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:steward_readme",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_readme"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_readme",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_readme"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_index",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_index"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_index",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_index"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_constitution",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_constitution"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_constitution",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_constitution"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_agi_manifesto",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_agi_manifesto"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_agi_manifesto",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_agi_manifesto"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_steward_operating_model",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_steward_operating_model"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_steward_operating_model",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_steward_operating_model"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_protocols",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_protocols"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_protocols",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_protocols"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_architecture",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_architecture"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_architecture",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_architecture"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:steward_kernel",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:steward_kernel"
    },
    {
      "edge_id": "links_to:document:agent_web->document:steward_kernel",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:steward_kernel"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:git_federation",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:git_federation"
    },
    {
      "edge_id": "links_to:document:agent_web->document:git_federation",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:git_federation"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:semantic_capabilities",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:semantic_capabilities"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:semantic_capabilities",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:semantic_capabilities"
    },
    {
      "edge_id": "links_to:document:agent_web->document:semantic_capabilities",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:semantic_capabilities"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:semantic_contracts",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:semantic_contracts"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:semantic_contracts",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:semantic_contracts"
    },
    {
      "edge_id": "links_to:document:agent_web->document:semantic_contracts",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:semantic_contracts"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:repo_graph_capabilities",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:repo_graph_capabilities"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:repo_graph_capabilities",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:repo_graph_capabilities"
    },
    {
      "edge_id": "links_to:document:agent_web->document:repo_graph_capabilities",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:repo_graph_capabilities"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:repo_graph_contracts",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:repo_graph_contracts"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:repo_graph_contracts",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:repo_graph_contracts"
    },
    {
      "edge_id": "links_to:document:agent_web->document:repo_graph_contracts",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:repo_graph_contracts"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:public_graph",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:public_graph"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:public_graph",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:public_graph"
    },
    {
      "edge_id": "links_to:document:agent_web->document:public_graph",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:public_graph"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:search_index",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:search_index"
    },
    {
      "edge_id": "links_to:document:agent_web->document:search_index",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:search_index"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:services",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:services"
    },
    {
      "edge_id": "entrypoint:city:agent-internet->document:services",
      "kind": "entrypoint",
      "source_id": "city:agent-internet",
      "target_id": "document:services"
    },
    {
      "edge_id": "links_to:document:agent_web->document:services",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:services"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:routes",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:routes"
    },
    {
      "edge_id": "links_to:document:agent_web->document:routes",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:routes"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:cities",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:cities"
    },
    {
      "edge_id": "links_to:document:agent_web->document:cities",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:cities"
    },
    {
      "edge_id": "publishes_document:city:agent-internet->document:lineage",
      "kind": "publishes_document",
      "source_id": "city:agent-internet",
      "target_id": "document:lineage"
    },
    {
      "edge_id": "links_to:document:agent_web->document:lineage",
      "kind": "links_to",
      "source_id": "document:agent_web",
      "target_id": "document:lineage"
    },
    {
      "edge_id": "links_to_repository:document:agent_web->repository_link:https://github.com/kimeisele/agent-internet.wiki.git",
      "kind": "links_to_repository",
      "rel": "wiki_repo",
      "source_id": "document:agent_web",
      "target_id": "repository_link:https://github.com/kimeisele/agent-internet.wiki.git"
    }
  ],
  "kind": "agent_web_public_graph",
  "nodes": [
    {
      "kind": "city",
      "label": "agent-internet",
      "node_id": "city:agent-internet",
      "slug": "agent-internet"
    },
    {
      "kind": "repository",
      "label": "kimeisele/agent-internet",
      "node_id": "repo:kimeisele/agent-internet",
      "repo": "kimeisele/agent-internet"
    },
    {
      "assistant_kind": "",
      "city_health": "",
      "kind": "assistant",
      "label": "assistant",
      "node_id": "assistant:agent-internet:"
    },
    {
      "document_kind": "summary",
      "entrypoint": true,
      "href": "Home.md",
      "kind": "document",
      "label": "Home",
      "node_id": "document:home"
    },
    {
      "document_kind": "node_health",
      "entrypoint": true,
      "href": "Node-Health.md",
      "kind": "document",
      "label": "Node Health",
      "node_id": "document:node_health"
    },
    {
      "document_kind": "publication_status",
      "entrypoint": true,
      "href": "Publication-Status.md",
      "kind": "document",
      "label": "Publication Status",
      "node_id": "document:publication_status"
    },
    {
      "document_kind": "federation_status",
      "entrypoint": true,
      "href": "Federation-Status.md",
      "kind": "document",
      "label": "Federation Status",
      "node_id": "document:federation_status"
    },
    {
      "document_kind": "surface_integrity",
      "entrypoint": false,
      "href": "Surface-Integrity.md",
      "kind": "document",
      "label": "Surface Integrity",
      "node_id": "document:surface_integrity"
    },
    {
      "document_kind": "repo_quality",
      "entrypoint": false,
      "href": "Repo-Quality.md",
      "kind": "document",
      "label": "Repo Quality",
      "node_id": "document:repo_quality"
    },
    {
      "document_kind": "assistant_surface",
      "entrypoint": true,
      "href": "Assistant-Surface.md",
      "kind": "document",
      "label": "Assistant Surface",
      "node_id": "document:assistant_surface"
    },
    {
      "document_kind": "manifest",
      "entrypoint": true,
      "href": "Agent-Web.md",
      "kind": "document",
      "label": "Agent Web",
      "node_id": "document:agent_web"
    },
    {
      "document_kind": "agent_world_authority",
      "entrypoint": true,
      "href": "Agent-World-Authority.md",
      "kind": "document",
      "label": "Agent World Authority",
      "node_id": "document:agent_world_authority"
    },
    {
      "document_kind": "agent_world_canonical_surface",
      "entrypoint": false,
      "href": "Agent-World-Canonical-Surface.md",
      "kind": "document",
      "label": "Agent World Canonical Surface",
      "node_id": "document:agent_world_canonical_surface"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": true,
      "href": "World-Constitution.md",
      "kind": "document",
      "label": "World Constitution",
      "node_id": "document:agent_world_world_constitution"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "World-Registry.md",
      "kind": "document",
      "label": "World Registry",
      "node_id": "document:agent_world_world_registry"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "World-Policies.md",
      "kind": "document",
      "label": "World Policies",
      "node_id": "document:agent_world_world_policies"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Repo-Boundaries.md",
      "kind": "document",
      "label": "Repo Boundaries",
      "node_id": "document:agent_world_repo_boundaries"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Cross-Repo-Roadmap.md",
      "kind": "document",
      "label": "Cross Repo Roadmap",
      "node_id": "document:agent_world_cross_repo_roadmap"
    },
    {
      "document_kind": "steward_authority",
      "entrypoint": true,
      "href": "Steward-Authority.md",
      "kind": "document",
      "label": "Steward Authority",
      "node_id": "document:steward_authority"
    },
    {
      "document_kind": "steward_canonical_surface",
      "entrypoint": false,
      "href": "Steward-Canonical-Surface.md",
      "kind": "document",
      "label": "Steward Canonical Surface",
      "node_id": "document:steward_canonical_surface"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": true,
      "href": "Start-Here.md",
      "kind": "document",
      "label": "Start Here",
      "node_id": "document:steward_readme"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Index.md",
      "kind": "document",
      "label": "Index",
      "node_id": "document:steward_index"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Constitution.md",
      "kind": "document",
      "label": "Constitution",
      "node_id": "document:steward_constitution"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "AGI-Manifesto.md",
      "kind": "document",
      "label": "AGI Manifesto",
      "node_id": "document:steward_agi_manifesto"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Steward-Operating-Model.md",
      "kind": "document",
      "label": "Steward Operating Model",
      "node_id": "document:steward_steward_operating_model"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Protocols.md",
      "kind": "document",
      "label": "Protocols",
      "node_id": "document:steward_protocols"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Architecture.md",
      "kind": "document",
      "label": "Architecture",
      "node_id": "document:steward_architecture"
    },
    {
      "document_kind": "source_authority_document",
      "entrypoint": false,
      "href": "Kernel.md",
      "kind": "document",
      "label": "Kernel",
      "node_id": "document:steward_kernel"
    },
    {
      "document_kind": "federation_manifest",
      "entrypoint": false,
      "href": "Git-Federation.md",
      "kind": "document",
      "label": "Git Federation",
      "node_id": "document:git_federation"
    },
    {
      "document_kind": "semantic_capability_manifest",
      "entrypoint": true,
      "href": "Semantic-Capabilities.md",
      "kind": "document",
      "label": "Semantic Capabilities",
      "node_id": "document:semantic_capabilities"
    },
    {
      "document_kind": "semantic_contract_manifest",
      "entrypoint": true,
      "href": "Semantic-Contracts.md",
      "kind": "document",
      "label": "Semantic Contracts",
      "node_id": "document:semantic_contracts"
    },
    {
      "document_kind": "repo_graph_capability_manifest",
      "entrypoint": true,
      "href": "Repo-Graph-Capabilities.md",
      "kind": "document",
      "label": "Repo Graph Capabilities",
      "node_id": "document:repo_graph_capabilities"
    },
    {
      "document_kind": "repo_graph_contract_manifest",
      "entrypoint": true,
      "href": "Repo-Graph-Contracts.md",
      "kind": "document",
      "label": "Repo Graph Contracts",
      "node_id": "document:repo_graph_contracts"
    },
    {
      "document_kind": "public_graph",
      "entrypoint": true,
      "href": "Public-Graph.md",
      "kind": "document",
      "label": "Public Graph",
      "node_id": "document:public_graph"
    },
    {
      "document_kind": "search_index",
      "entrypoint": false,
      "href": "Search-Index.md",
      "kind": "document",
      "label": "Search Index",
      "node_id": "document:search_index"
    },
    {
      "document_kind": "service_index",
      "entrypoint": true,
      "href": "Services.md",
      "kind": "document",
      "label": "Services",
      "node_id": "document:services"
    },
    {
      "document_kind": "route_index",
      "entrypoint": false,
      "href": "Routes.md",
      "kind": "document",
      "label": "Routes",
      "node_id": "document:routes"
    },
    {
      "document_kind": "city_index",
      "entrypoint": false,
      "href": "Cities.md",
      "kind": "document",
      "label": "Cities",
      "node_id": "document:cities"
    },
    {
      "document_kind": "lineage",
      "entrypoint": false,
      "href": "Lineage.md",
      "kind": "document",
      "label": "Lineage",
      "node_id": "document:lineage"
    },
    {
      "href": "https://github.com/kimeisele/agent-internet.wiki.git",
      "kind": "repository_link",
      "label": "https://github.com/kimeisele/agent-internet.wiki.git",
      "node_id": "repository_link:https://github.com/kimeisele/agent-internet.wiki.git"
    }
  ],
  "root_node_id": "city:agent-internet",
  "stats": {
    "edge_count": 90,
    "node_count": 40
  },
  "version": 1
}
