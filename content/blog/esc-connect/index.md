---
title: "Introducing ESC Connect: Integrate Any Secret Source with Pulumi ESC"
date: 2025-12-01
allow_long_title: true
meta_desc: "ESC Connect enables you to integrate any custom or proprietary secret source with Pulumi ESC through simple HTTPS adapters, without waiting for native support."
meta_image: meta.png
authors:
- claire-gaestel
tags:
- esc
- secrets
- features
---

We're excited to announce ESC Connect — a new capability that lets you integrate any secret source with [Pulumi ESC](/product/esc/) by building simple HTTPS adapter services. If you've ever needed to pull secrets from a proprietary system, a legacy tool, or a third-party service that doesn't have native ESC support, you no longer have to wait for us to build a provider. You can build your own adapter in an afternoon and start using it immediately.

<!--more-->

Pulumi ESC has [native integrations](/docs/esc/integrations/) with popular secret management systems like [AWS Secrets Manager](/docs/esc/integrations/dynamic-secrets/aws-secrets/), [Azure KeyVault](/docs/esc/integrations/dynamic-secrets/azure-secrets/), [HashiCorp Vault](/docs/esc/integrations/dynamic-secrets/vault-secrets/), [1Password](/docs/esc/integrations/dynamic-secrets/1password-secrets/), and others. But in real-world infrastructure, you often need to work with systems that fall outside this list. Maybe you built a custom secret management system years ago and it's still running in production. Maybe you're using a niche third-party service. Maybe your secrets are locked behind a firewall in a legacy system that predates modern APIs.

ESC Connect changes this by letting you build simple HTTPS adapter services using the [`external` provider](/docs/esc/integrations/dynamic-secrets/external/). Your adapter handles requests from ESC, fetches secrets from your custom source, and returns them. ESC handles authentication with signed JWT tokens, so you get fine-grained control over access without building a complete security infrastructure.

## Building an adapter

Here's an [ESC environment](/docs/esc/environments/) configuration that uses ESC Connect:

```yaml
values:
  customSecrets:
    fn::open::external:
      url: https://my-adapter.example.com/fetch-secrets
      request:
        secretName: DATABASE_PASSWORD
```

When you open this environment, ESC makes an authenticated POST request to your adapter. Your adapter validates the JWT token, fetches the secret from your source, and returns it.

Here's a reusable validation helper you can copy into any adapter:

```typescript
class ESCRequestValidator {
    private client: jwksClient.JwksClient;

    constructor(jwksUrl: string = "https://api.pulumi.com/.well-known/jwks.json") {
        this.client = jwksClient({
            jwksUri: jwksUrl,
            cache: true,
            cacheMaxAge: 600000,
        });
    }

    async validateRequest(event: APIGatewayProxyEvent): Promise<{
        claims: jwt.JwtPayload;
        requestBody: any;
    }> {
        // Extract and verify JWT from Authorization header
        const authHeader = event.headers.Authorization || event.headers.authorization;
        if (!authHeader?.startsWith("Bearer ")) {
            throw new Error("Missing or invalid Authorization header");
        }

        const token = authHeader.substring(7);
        const requestBody = event.body || "{}";

        // Verify JWT signature using Pulumi's JWKS
        const claims = await this.verifyJWT(token);

        // Verify audience matches adapter URL
        const requestUrl = `https://${event.headers.Host}${event.requestContext.path}`;
        if (claims.aud !== requestUrl) {
            throw new Error("Audience mismatch");
        }

        // Verify body hash to prevent replay attacks
        if (!this.verifyBodyHash(requestBody, claims.body_hash)) {
            throw new Error("Body hash verification failed");
        }

        return { claims, requestBody: JSON.parse(requestBody) };
    }
    // ... (additional helper methods)
}
```

Use it in your adapter:

```typescript
const validator = new ESCRequestValidator();

const handler = async (event: APIGatewayProxyEvent) => {
    const { claims, requestBody } = await validator.validateRequest(event);

    // Fetch secret from your source
    const secret = await fetchFromYourSource(requestBody.secretName);

    return {
        statusCode: 200,
        body: JSON.stringify({ value: secret }),
    };
};
```

Once deployed, the secrets become available in your ESC environment:

```yaml
environmentVariables:
  DB_PASSWORD: ${customSecrets.response.value}
```

The [documentation](/docs/esc/integrations/dynamic-secrets/external/) includes a complete implementation with all helper methods and security best practices.

## Automated Rotation

ESC Connect also supports [automated secret rotation](/docs/esc/environments/rotation/) through `fn::rotate::external`. Your rotation adapter receives the current credential state, generates new credentials, updates your target system, and returns the new state. ESC handles scheduling and maintains both current and previous credentials during transitions for zero-downtime rotation.

```yaml
values:
  rotatedCredentials:
    fn::rotate::external:
      inputs:
        url: https://my-adapter.example.com/rotate
        request:
          service: database
          environment: production
```

The [rotation documentation](/docs/esc/integrations/rotated-secrets/external/) covers state management, dual-secret strategies, and implementation patterns.

## Try it out

ESC Connect is available now in Pulumi ESC. We've created a deployable reference implementation on AWS Lambda that you can use as a starting point:

[![Deploy this example with Pulumi](https://get.pulumi.com/new/button.svg)](https://app.pulumi.com/new?template=https://github.com/pulumi/examples/blob/master/aws-ts-esc-external-adapter-lambda/README.md)

The example includes the `ESCRequestValidator` class shown above and demonstrates:

- JWT validation with Pulumi Cloud's JWKS
- Request integrity checking with body hash verification
- Inline Lambda deployment using Pulumi's function serialization
- CloudWatch logging for debugging

Deploy it with:

```bash
git clone https://github.com/pulumi/examples.git
cd examples/aws-ts-esc-external-adapter-lambda
npm install
pulumi up
```

Check out the documentation for the [external provider](/docs/esc/integrations/dynamic-secrets/external/) and [external rotation](/docs/esc/integrations/rotated-secrets/external/) to learn more about building production adapters.

To learn more about Pulumi ESC, explore the [ESC documentation](/docs/esc/) or [get started for free](/docs/esc/get-started/). If you build an adapter for a system that others might find useful, share it in the [Pulumi Community Slack](https://slack.pulumi.com) — we'd love to see what you build.
