# Gangplank Helm Chart

## Gateway API HTTPRoute

HTTPRoute is off by default and can run alongside Ingress.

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

Parent references pass through unchanged, including `kind: ListenerSet`.
By default, all paths route to the Gangplank Service. Set `httpRoute.rules`
to replace that rule, including its `backendRefs`.
