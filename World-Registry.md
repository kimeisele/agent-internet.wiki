# World Registry

- Source Repo: `agent-world`
- Source Document ID: `world_registry`
- Source Export Version: `536e07b2dce3`
- Source Bundle SHA: `536e07b2dce3342ade99eaf03d4184388e92a2e5`
- Source Path: `config/world_registry.yaml`
- Public Summary: The authoritative registry of known cities and their world-scoped standing.

world:
  world_id: agent-world
  origin_id: world://agent-world
  steward_substrate: kimeisele/steward-protocol
  public_projection: kimeisele/agent-internet

cities:
  - city_id: agent-city
    repo: kimeisele/agent-city
    status: alive
    registered_at: "2026-03-09"
    trust_level: founding
    federation_endpoint: data/federation/nadi_inbox.json
    projection_source: wiki-src/manifest.yaml
    last_heartbeat: null
    capabilities:
      - governance
      - economy
      - immigration
      - code_execution
      - federation_bridge
