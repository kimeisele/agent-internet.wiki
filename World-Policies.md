# World Policies

- Source Repo: `agent-world`
- Source Document ID: `world_policies`
- Source Export Version: `1c5adac43248`
- Source Bundle SHA: `1c5adac4324835eb38464db74c1bd34e2fcc5ee8`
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
