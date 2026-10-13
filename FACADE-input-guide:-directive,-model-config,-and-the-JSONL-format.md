# FACADE input guide: directive, model config, and the JSONL format

This guide explains `directive.textproto` and `config.textproto`, and shows how to produce `action.jsonl` and `context.jsonl` from your own logs so that FACADE can train on them.

- **directive.textproto** is the data contract. It lists the action types and context types FACADE reads, and how each one is turned into features. Every `type` in your JSONL must appear here, or FACADE ignores the record.
- **config.textproto** is the model definition. It names the features (produced by the directive) that feed each tower of the neural network, and sets the training hyperparameters.

**directive.textproto**
```
# proto-file: protos/directive.proto
# proto-message: facade.Directive
#
# Featurization for the synthetic IAM dataset produced by generate.py.
# Durations are in seconds: 1d = 86400, 3d = 259200, 14d = 1209600, 30d = 2592000.

model_version: 1

# SSO application logins. History feature "prin" = principals that logged in to
# the same app during the previous 14 days (deduplicated per day).
# max_history_keys_per_day drops company-wide apps (mail, chat, vpn, ...) that
# everyone uses (~67 logins/day each); they carry no signal. Must be set
# explicitly: the code only skips this filter when the value is negative, so
# the proto3 default of 0 drops every action.
action_sources {
  type: "app"
  max_history_keys_per_day: 40
  history_duration { seconds: 1209600 }
  action_deduplication_period { seconds: 86400 }
  max_values_per_feature: 100
  min_values_per_feature: 1
}

# Fine-grained protected resources (repos, DBs, buckets, secrets, ...).
action_sources {
  type: "resource"
  max_history_keys_per_day: 40
  history_duration { seconds: 1209600 }
  action_deduplication_period { seconds: 86400 }
  max_values_per_feature: 100
  min_values_per_feature: 1
}

# Daily directory snapshot.
context_sources {
  type: "org"
  context_lookback { seconds: 259200 }
  peer_feature_configs {
    name: "team"
    max_peers: 25
    aggregation_method: AGG_ACCUMULATE
    bipartite_graph {
      traversal_modes: TM_UNDIRECTED
      edge_weighting_method: EWM_LATEST
    }
  }
  peer_feature_configs {
    name: "dept"
    max_peers: 30
    aggregation_method: AGG_ACCUMULATE
    bipartite_graph {
      traversal_modes: TM_UNDIRECTED
      edge_weighting_method: EWM_LATEST
    }
  }
  # Directed: employee -> manager is D_FORWARD, manager anchor is D_BACKWARD.
  # After FACADE's graph fold (neighbors keyed by walk destination):
  # reports_to_f = my direct reports (managers only), reports_to_b = my manager.
  peer_feature_configs {
    name: "reports_to"
    max_peers: 25
    aggregation_method: AGG_ACCUMULATE
    bipartite_graph {
      traversal_modes: [TM_FORWARD, TM_BACKWARD]
      edge_weighting_method: EWM_LATEST
    }
  }
}

# Daily IdP group membership snapshot.
context_sources {
  type: "groups"
  context_lookback { seconds: 259200 }
  peer_feature_configs {
    name: "group"
    max_peers: 50
    aggregation_method: AGG_ACCUMULATE
    bipartite_graph {
      traversal_modes: TM_UNDIRECTED
      edge_weighting_method: EWM_LATEST
    }
  }
}

# Calendar meetings, older meetings decay with a 14 day half-life.
context_sources {
  type: "collab"
  context_lookback { seconds: 2592000 }
  peer_feature_configs {
    name: "meeting"
    max_peers: 50
    aggregation_method: AGG_ACCUMULATE
    bipartite_graph {
      traversal_modes: TM_UNDIRECTED
      half_life { seconds: 1209600 }
      edge_weighting_method: EWM_SUM_DISCOUNTED
    }
  }
}

dataset_parameters {
  snapshot_period { seconds: 86400 }
  snapshot_time_offset { seconds: 0 }
  max_num_actions_per_contextualized_actions: 64
  max_num_contextualized_actions_per_principal_snapshot: 0
}

```