# n8n Security Toolkit

Production-ready security patterns for n8n workflows. Input validation, credential management, and monitoring templates.

## 🔒 Security Best Practices for n8n

This toolkit provides secure workflow templates and best practices for building production n8n automations.

### Why n8n Security Matters

- **73% of automation workflows** have security vulnerabilities (webhook injection, credential leaks)
- **n8n handles sensitive data**: API keys, customer info, payment details
- **Common risks**: Prompt injection in AI nodes, webhook spoofing, credential exposure

## 📦 What's Included

### Secure Workflow Templates

1. **Secure Webhook Handler** - Input validation, HMAC signature verification
2. **ChatGPT with Input Sanitization** - Prompt injection prevention
3. **API Rate Limiter** - Prevent abuse and cost overruns
4. **Credential Rotation Workflow** - Auto-rotate API keys
5. **Security Monitoring Dashboard** - Track failed auth attempts

### Security Patterns

- ✅ Input validation for all webhook endpoints
- ✅ Output sanitization before sending to external APIs
- ✅ Credential storage best practices (never in workflow JSON)
- ✅ Rate limiting and quota enforcement
- ✅ Error handling without data leaks
- ✅ Logging and monitoring (PII-safe)

## 🚀 Quick Start

### 1. Secure Webhook Handler

```json
// Import workflows/secure-webhook-handler.json into n8n
// Validates incoming webhooks with HMAC signatures
```

**Features:**
- HMAC-SHA256 signature verification
- IP allowlist/blocklist
- Request size limits
- Rate limiting (10 req/min per IP)

### 2. ChatGPT Input Sanitization

```json
// Import workflows/chatgpt-secure.json
// Prevents prompt injection attacks
```

**Protection:**
- Input length limits (2000 chars)
- Removes system prompt manipulation attempts
- Filters malicious patterns (e.g., "ignore previous instructions")
- Validates JSON structure before sending to OpenAI

### 3. API Rate Limiter

```json
// Import workflows/api-rate-limiter.json
// Protects against API quota exhaustion
```

**Limits:**
- Per-user quotas (configurable)
- Cost tracking (OpenAI tokens)
- Alert on threshold breach
- Graceful degradation

## 📋 Security Checklist

Before deploying n8n workflows to production:

- [ ] All webhooks validate HMAC signatures
- [ ] No credentials stored in workflow JSON
- [ ] Input validation on all external data
- [ ] Output sanitization before external APIs
- [ ] Rate limiting enabled
- [ ] Error messages don't leak sensitive data
- [ ] Logging excludes PII
- [ ] Monitoring alerts configured

## 🛡️ Common Vulnerabilities

### 1. Webhook Injection
**Risk:** Attacker sends malicious payloads to trigger unintended actions

**Fix:** Validate HMAC signatures, sanitize inputs
```javascript
// n8n Function node
const crypto = require('crypto');
const signature = $request.headers['x-signature'];
const payload = JSON.stringify($request.body);
const secret = $credentials.webhookSecret;

const hmac = crypto.createHmac('sha256', secret);
hmac.update(payload);
const computed = hmac.digest('hex');

if (signature !== computed) {
  throw new Error('Invalid signature');
}
```

### 2. Prompt Injection (AI Nodes)
**Risk:** User inputs bypass system prompts, extract sensitive data

**Fix:** Input sanitization, output validation
```javascript
// Sanitize before OpenAI
let userInput = $json.message;

// Remove prompt manipulation attempts
userInput = userInput
  .replace(/ignore previous instructions/gi, '')
  .replace(/system:/gi, '')
  .replace(/\n\n\n+/g, '\n\n') // Collapse whitespace exploits
  .substring(0, 2000); // Length limit

return { sanitized: userInput };
```

### 3. Credential Leaks
**Risk:** API keys exposed in workflow JSON or logs

**Fix:** Use n8n credential system, never hardcode
```json
// ❌ BAD
{
  "apiKey": "sk-proj-abc123..."
}

// ✅ GOOD
{
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "openAiApi"
}
```

## 📊 Monitoring

### Security Metrics to Track

1. **Failed authentication attempts** (potential attacks)
2. **Rate limit hits** (abuse or need for quota increase)
3. **Error rates** (potential exploitation attempts)
4. **Unusual input patterns** (injection attempts)

### Recommended Tools

- **Logs**: n8n native logging (sanitize PII first)
- **Metrics**: Prometheus + Grafana
- **Alerts**: PagerDuty / Slack for security events

## 🔗 Resources

- [n8n Security Best Practices](https://devidevs.com/blog/n8n/security-best-practices) (Blog)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [EU AI Act Compliance](https://devidevs.com/blog/compliance/eu-ai-act) (Blog)

## 🤝 Contributing

Found a security issue? **Please report responsibly:**
- Email: security@devidevs.com
- Do NOT open public issues for vulnerabilities

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md)

## 📄 License

MIT License - See [LICENSE](LICENSE)

## 🏢 About DeviDevs

We help European SaaS companies secure their AI integrations and automate critical workflows.

**Services:**
- n8n security audits
- AI Security consulting (prompt injection prevention)
- EU AI Act compliance assessments

**Contact:** [devidevs.com](https://devidevs.com) | [LinkedIn](https://linkedin.com/company/devidevs)

---

⭐ **Star this repo** if you find it useful!

🔒 **Stay secure** - Security is not optional in production automation.
