# Administrator Guide - LLM Proxy Management

## EC2 Setup Requirements

### IAM Instance Profile

Create an IAM role with the following policy and attach it to your EC2 instance:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": [
                "arn:aws:bedrock:eu-west-1::foundation-model/anthropic.claude-*",
                "arn:aws:bedrock:eu-west-1::foundation-model/eu.anthropic.claude-*"
            ]
        }
    ]
}
```

### Security Groups

| Type | Port | Source | Description |
|------|------|--------|-------------|
| Inbound | 4000 | ALB Security Group | LiteLLM proxy |
| Inbound | 22 | Your IP | SSH access |
| Outbound | 443 | 0.0.0.0/0 | AWS Bedrock API |

---

## Initial Setup

### 1. Generate Strong Secrets

```bash
# Generate master key
openssl rand -base64 32

# Generate postgres password
openssl rand -base64 32
```

Update `.env` with the generated values.

### 2. Start the Proxy

```bash
docker-compose up -d
```

### 3. Verify Health

```bash
# Check containers are running
docker ps

# Check health endpoint
curl http://localhost:4000/health

# View logs
docker-compose logs -f
```

---

## Developer Key Management

### Create a Key for a Developer

```bash
curl -X POST http://localhost:4000/key/generate \
  -H "Authorization: Bearer ${LITELLM_MASTER_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "key_alias": "dev-john-smith",
    "user_id": "john.smith@company.com",
    "team_id": "engineering",
    "max_budget": 100,
    "budget_duration": "30d",
    "tpm_limit": 50000,
    "rpm_limit": 30
  }'
```

Response will include the API key (starts with `sk-`). Share this securely with the developer.

### List All Keys

```bash
curl http://localhost:4000/key/info \
  -H "Authorization: Bearer ${LITELLM_MASTER_KEY}"
```

### View Key Usage

```bash
curl "http://localhost:4000/key/info?key=sk-xxxxx" \
  -H "Authorization: Bearer ${LITELLM_MASTER_KEY}"
```

### Update Key Limits

```bash
curl -X POST http://localhost:4000/key/update \
  -H "Authorization: Bearer ${LITELLM_MASTER_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "sk-xxxxx",
    "max_budget": 200,
    "rpm_limit": 60
  }'
```

### Revoke a Key

```bash
curl -X POST http://localhost:4000/key/delete \
  -H "Authorization: Bearer ${LITELLM_MASTER_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "keys": ["sk-xxxxx"]
  }'
```

---

## Rate Limit Settings

| Parameter | Description | Default |
|-----------|-------------|---------|
| `max_budget` | Dollar limit per period | None |
| `budget_duration` | Reset period (1d, 7d, 30d) | None |
| `tpm_limit` | Tokens per minute | 100000 |
| `rpm_limit` | Requests per minute | 60 |
| `max_parallel_requests` | Concurrent requests | None |

---

## Monitoring

### View Usage Stats

```bash
curl http://localhost:4000/spend/logs \
  -H "Authorization: Bearer ${LITELLM_MASTER_KEY}"
```

### View Logs

```bash
# All logs
docker-compose logs -f

# LiteLLM only
docker-compose logs -f litellm-proxy
```

---

## Maintenance

### Update LiteLLM

```bash
docker-compose pull
docker-compose up -d
```

### Backup Database

```bash
docker exec litellm-postgres pg_dump -U litellm litellm > backup_$(date +%Y%m%d).sql
```

### Restore Database

```bash
cat backup.sql | docker exec -i litellm-postgres psql -U litellm litellm
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Key generation fails | Ensure DATABASE_URL is set and postgres is healthy |
| Rate limit errors | Check key limits with `/key/info` |
| Bedrock 403 errors | Verify IAM role has Bedrock permissions |
| Container unhealthy | Check `docker-compose logs litellm-proxy` |
