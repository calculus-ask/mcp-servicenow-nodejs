# ServiceNow MCP Server - Kubernetes Deployment Guide

## Quick Fix for OAuth Authentication

If you're seeing the error:
```
Error: Missing ServiceNow credentials. Create config/servicenow-instances.json or set SERVICENOW_INSTANCE_URL, SERVICENOW_USERNAME, SERVICENOW_PASSWORD in .env
```

This means the OAuth environment variables are not properly configured. The fix has been applied to:
- `templates/configmap.yaml` - Changed `SERVICENOW_GRANT_TYPE` to `SERVICENOW_OAUTH_GRANT_TYPE`
- `templates/deployment.yaml` - Updated environment variable reference

After applying these changes, redeploy:
```bash
helm upgrade snow-mcp ./helm/happy-platform-mcp -n happy-platform
```

---

## Overview
This guide explains how to deploy the ServiceNow MCP Server to Kubernetes using Helm with OAuth client credentials authentication.

## Configuration Changes Made

### 1. OAuth Client Credentials Support
The Helm chart now supports OAuth authentication with `client_credentials` grant type, matching the local configuration format:

```json
{
  "name": "dev",
  "url": "https://dev191305.service-now.com",
  "authType": "oauth",
  "grantType": "client_credentials",
  "clientId": "bed4f97b16654e3bad9220d993bbede3",
  "clientSecret": "glwtyl8JET:&c)E`md7nM{KB!X89.}o[",
  "default": true
}
```

### 2. Updated Files
- **values.yaml**: Changed auth type from "oauth2" to "oauth" with grant type support
- **configmap.yaml**: Added `SERVICENOW_GRANT_TYPE` environment variable
- **deployment.yaml**: Updated to use "oauth" instead of "oauth2" condition
- **secret.yaml**: Renamed secret field from `oauth2ClientSecret` to `oauthClientSecret`

## Deployment Steps

### 1. Update Values (if needed)
Edit `helm/happy-platform-mcp/values.yaml` to customize your deployment:

```yaml
servicenow:
  instance:
    name: "dev"
    url: "https://your-instance.service-now.com"
  auth:
    type: "oauth"
    oauth:
      grantType: "client_credentials"
      clientId: "your-client-id"
      # clientSecret in secret.data below

secret:
  create: true
  data:
    oauthClientSecret: "your-client-secret"
```

### 2. Install/Upgrade with Helm

```bash
# Install new deployment
helm install snow-mcp ./helm/happy-platform-mcp

# Or upgrade existing deployment
helm upgrade snow-mcp ./helm/happy-platform-mcp

# With custom values file
helm upgrade snow-mcp ./helm/happy-platform-mcp -f custom-values.yaml
```

### 3. Verify Deployment

```bash
# Check pod status
kubectl get pods -l app.kubernetes.io/name=snow-mcp

# Check logs
kubectl logs -l app.kubernetes.io/name=snow-mcp -f

# Check service
kubectl get svc -l app.kubernetes.io/name=snow-mcp
```

### 4. Test the Service

```bash
# Port forward to local machine
kubectl port-forward svc/snow-mcp 3000:3000

# Test health endpoint
curl http://localhost:3000/health

# Test MCP endpoint
curl http://localhost:3000/sse
```

## Environment Variables Set

The deployment automatically configures these environment variables:

### OAuth Configuration
- `SERVICENOW_INSTANCE_URL`: ServiceNow instance URL
- `SERVICENOW_AUTH_TYPE`: Set to "oauth"
- `SERVICENOW_GRANT_TYPE`: Set to "client_credentials"
- `SERVICENOW_CLIENT_ID`: OAuth client ID (from ConfigMap)
- `SERVICENOW_CLIENT_SECRET`: OAuth client secret (from Secret)
- `SERVICENOW_OAUTH_SCOPE`: OAuth scope (default: "useraccount")
- `SERVICENOW_OAUTH_AUTH_URL`: OAuth authorization URL
- `SERVICENOW_OAUTH_TOKEN_URL`: OAuth token URL

### Server Configuration
- `PORT`: Server port (default: 3000)
- `DEBUG`: Debug mode (default: true)

### Optional Docs Configuration
- `HAPPY_DOCS_ENABLE_LOCAL_INDEX`: Enable local docs index
- `HAPPY_DOCS_CACHE_DIR`: Cache directory for docs
- `HAPPY_DOCS_ENABLE_VECTOR`: Enable vector search
- `HAPPY_DOCS_EMBEDDING_PROVIDER`: Embedding provider

## Security Best Practices

### Production Deployment

1. **Use External Secrets**: Don't store secrets in values.yaml
   ```yaml
   secret:
     create: false
     existingSecret: "snow-mcp-secrets"
   ```

2. **Create Secret Separately**:
   ```bash
   kubectl create secret generic snow-mcp-secrets \
     --from-literal=SERVICENOW_CLIENT_SECRET='your-secret'
   ```

3. **Use Sealed Secrets or External Secrets Operator**:
   - [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
   - [External Secrets Operator](https://external-secrets.io/)

4. **Enable RBAC**: Ensure proper service account permissions

5. **Network Policies**: Restrict pod-to-pod communication

## Troubleshooting

### Pod CrashLoopBackOff

Check logs for credential errors:
```bash
kubectl logs -l app.kubernetes.io/name=snow-mcp --tail=50
```

Common issues:
- Missing `SERVICENOW_CLIENT_SECRET` in secret
- Wrong auth type (must be "oauth" not "oauth2")
- Missing `SERVICENOW_GRANT_TYPE` environment variable

### Connection Refused

Check service and endpoints:
```bash
kubectl get svc snow-mcp
kubectl get endpoints snow-mcp
```

### Authentication Failures

Verify OAuth credentials:
```bash
# Get secret value (base64 encoded)
kubectl get secret snow-mcp -o jsonpath='{.data.SERVICENOW_CLIENT_SECRET}' | base64 -d

# Test OAuth token endpoint manually
curl -X POST https://your-instance.service-now.com/oauth_token.do \
  -d "grant_type=client_credentials" \
  -d "client_id=your-client-id" \
  -d "client_secret=your-client-secret"
```

## Monitoring

### Health Checks

The deployment includes liveness and readiness probes:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 10
  periodSeconds: 30

readinessProbe:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 5
  periodSeconds: 10
```

### Metrics (Future)

Consider adding Prometheus metrics:
- Request count
- Response times
- Error rates
- OAuth token refresh count

## Scaling

### Horizontal Pod Autoscaling

Enable HPA in values.yaml:
```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

### Resource Limits

Adjust based on your workload:
```yaml
resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 500m
    memory: 512Mi
```

## Support

For issues or questions:
1. Check pod logs: `kubectl logs -l app.kubernetes.io/name=snow-mcp`
2. Review ServiceNow instance connectivity
3. Verify OAuth credentials are correct
4. Check Kubernetes events: `kubectl get events --sort-by='.lastTimestamp'`

## Made with Bob