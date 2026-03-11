# World Policies

- Source Repo: `agent-world`
- Source Document ID: `world_policies`
- Source Export Version: `a89d0e07ef9f`
- Source Bundle SHA: `bd48a67ceb6b262a4a562b3c451dd899f2a94f64`
- Source Path: `config/world_policies.yaml`
- Public Summary: Declared global policy rules that sit above any single city runtime.

policies:
  - id: city_autonomy_limits
    rule: No city may unilaterally exile another city.
    enforcement: world_governance_gate
    requires: supermajority_of_cities
  - id: cross_city_visa_recognition
    rule: CITIZEN visas issued by founding or verified cities may be recognized across the world.
    enforcement: declarative
    trust_minimum: verified
  - id: federation_bandwidth_quota
    rule: No city may consume more than 30 percent of the shared federation message budget within one hour.
    enforcement: world_rate_limiter
    window_s: 3600
