# ServiceNow MCP Server Helm Chart

This Helm chart deploys the ServiceNow MCP (Model Context Protocol) Server on a Kubernetes cluster.

## Prerequisites

- Kubernetes 1.19+
- Helm 3.2.0+
- ServiceNow instance with OAuth2 or Basic authentication configured

## Installation

### Quick Start

```bash
# Install with default values (OAuth2)
helm install snow-mcp ./helm/happy-platform-mcp

# Install with custom values
helm install snow-mcp ./helm/happy-platform-mcp -f my-values.yaml

# Install in a specific namespace
helm install snow-mcp ./helm/happy-platform-mcp --namespace servicenow --create-namespace
```

### Configuration

#### OAuth2 Authentication (Default)

```yaml
servicenow:
  instance:
    url: "https://your-instance.service-now.com"
  auth:
    type: "oauth2"
    oauth2:
      clientId: "your-client-id"
      scope: "useraccount"
      authorizationUrl: "https://your-instance.service-now.com/oauth_auth.do"
      tokenUrl: "https://your-instance.service-now.com/oauth_token.do"

secret:
  create: true
  data:
    oauth2ClientSecret: "your-client-secret"
```

#### Basic Authentication

```yaml
servicenow:
  instance:
    url: "https://your-instance.service-now.com"
  auth:
    type: "basic"
    basic:
      username: "your-username"

secret:
  create: true
  data:
    basicPassword: "your-password"
```

#### Using Existing Secret

For production environments, it's recommended to create the secret separately:

```bash
# Create secret manually
kubectl create secret generic snow-mcp-secret \
  --from-literal=SERVICENOW_CLIENT_SECRET='your-client-secret' \
  --namespace servicenow

# Reference existing secret in values.yaml
secret:
  create: false
  existingSecret: "snow-mcp-secret"
```

## Configuration Parameters

### Global Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of replicas | `1` |
| `image.repository` | Image repository | `happy-platform-mcp` |
| `image.tag` | Image tag | `3.2.3` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |

### ServiceNow Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `servicenow.instance.url` | ServiceNow instance URL | `https://dev191305.service-now.com` |
| `servicenow.auth.type` | Authentication type (oauth2/basic) | `oauth2` |
| `servicenow.auth.oauth2.clientId` | OAuth2 client ID | `""` |
| `servicenow.auth.oauth2.scope` | OAuth2 scope | `useraccount` |
| `servicenow.auth.oauth2.authorizationUrl` | OAuth2 authorization URL | `""` |
| `servicenow.auth.oauth2.tokenUrl` | OAuth2 token URL | `""` |

### Service Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `service.type` | Kubernetes service type | `ClusterIP` |
| `service.port` | Service port | `3000` |
| `service.targetPort` | Container port | `3000` |

### Ingress Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `""` |
| `ingress.hosts` | Ingress hosts | `[{host: "snow-mcp.local", paths: [{path: "/", pathType: "Prefix"}]}]` |

### Resource Limits

| Parameter | Description | Default |
|-----------|-------------|---------|
| `resources.limits.cpu` | CPU limit | `500m` |
| `resources.limits.memory` | Memory limit | `512Mi` |
| `resources.requests.cpu` | CPU request | `250m` |
| `resources.requests.memory` | Memory request | `256Mi` |

### Autoscaling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `autoscaling.enabled` | Enable HPA | `false` |
| `autoscaling.minReplicas` | Minimum replicas | `1` |
| `autoscaling.maxReplicas` | Maximum replicas | `10` |
| `autoscaling.targetCPUUtilizationPercentage` | Target CPU % | `80` |

## Environment Variables Mapping

The chart automatically maps ServiceNow configuration to environment variables:

| Helm Value | Environment Variable |
|------------|---------------------|
| `servicenow.instance.url` | `SERVICENOW_INSTANCE_URL` |
| `servicenow.auth.type` | `SERVICENOW_AUTH_TYPE` |
| `servicenow.auth.oauth2.clientId` | `SERVICENOW_CLIENT_ID` |
| `secret.data.oauth2ClientSecret` | `SERVICENOW_CLIENT_SECRET` |
| `servicenow.auth.oauth2.scope` | `SERVICENOW_OAUTH_SCOPE` |
| `servicenow.auth.oauth2.authorizationUrl` | `SERVICENOW_OAUTH_AUTH_URL` |
| `servicenow.auth.oauth2.tokenUrl` | `SERVICENOW_OAUTH_TOKEN_URL` |
| `servicenow.auth.basic.username` | `SERVICENOW_USERNAME` |
| `secret.data.basicPassword` | `SERVICENOW_PASSWORD` |

## Upgrading

```bash
# Upgrade to new version
helm upgrade snow-mcp ./helm/happy-platform-mcp

# Upgrade with new values
helm upgrade snow-mcp ./helm/happy-platform-mcp -f new-values.yaml
```

## Uninstallation

```bash
# Uninstall the release
helm uninstall snow-mcp

# Uninstall from specific namespace
helm uninstall snow-mcp --namespace servicenow
```

## Troubleshooting

### Check Pod Status
```bash
kubectl get pods -l app.kubernetes.io/name=snow-mcp
```

### View Logs
```bash
kubectl logs -f deployment/snow-mcp
```

### Check Configuration
```bash
# View ConfigMap
kubectl get configmap snow-mcp -o yaml

# View Secret (base64 encoded)
kubectl get secret snow-mcp -o yaml
```

### Test Health Endpoint
```bash
kubectl port-forward svc/snow-mcp 3000:3000
curl http://localhost:3000/health
```

## Security Considerations

1. **Secrets Management**: Use external secret management systems (Vault, AWS Secrets Manager) for production
2. **TLS/HTTPS**: Enable ingress with TLS for production deployments
3. **Network Policies**: Implement network policies to restrict pod communication
4. **RBAC**: Use least-privilege service accounts
5. **Image Security**: Scan images for vulnerabilities regularly

## Examples

### Production Deployment with Ingress

```yaml
# production-values.yaml
replicaCount: 3

ingress:
  enabled: true
  className: "nginx"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  hosts:
    - host: snow-mcp.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: snow-mcp-tls
      hosts:
        - snow-mcp.example.com

resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

secret:
  create: false
  existingSecret: "snow-mcp-prod-secret"
```

```bash
helm install snow-mcp ./helm/happy-platform-mcp \
  -f production-values.yaml \
  --namespace production \
  --create-namespace
```

## Support

For issues and questions:
- GitHub: https://github.com/Happy-Technologies-LLC/happy-platform-mcp
- Documentation: https://github.com/Happy-Technologies-LLC/happy-platform-mcp/tree/main/docs

## License

Apache License 2.0