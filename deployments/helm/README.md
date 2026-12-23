# Gangplank Helm Chart

This directory contains a Kubernetes Helm chart to deploy Gangplank.

## Gateway API HTTPRoute

HTTPRoute is off by default and can run alongside Ingress. It requires the
[Gateway API](https://gateway-api.sigs.k8s.io/) CRDs to be installed in the
cluster, and `httpRoute.parentRefs` must name at least one parent.

```yaml
httpRoute:
  enabled: true
  parentRefs:
    - name: public
      namespace: ingress
  hostnames: [gangplank.example.com]
  labels: {}
  annotations: {}
```

Parent references pass through unchanged, including `kind: ListenerSet`,
which requires Gateway API v1.5.0 or later.
By default, all paths route to the Gangplank Service. Set `httpRoute.rules`
to replace that rule, including its `backendRefs`.
