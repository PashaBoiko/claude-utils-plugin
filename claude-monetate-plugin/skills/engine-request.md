# /monetate-engine - Engine API Request Builder

Generate Monetate Engine API requests for server-side or headless personalization.

## Usage

```
/monetate-engine <use-case> [options]
```

## Instructions

When the user invokes this skill:

1. **Identify the use case**:
   - Product page personalization
   - Cart recommendations
   - Homepage hero content
   - Search results personalization
   - Mobile app personalization
   - Server-side rendering

2. **Gather required information**:
   - Account channel ID (format: `a-{id}/p/{domain}`)
   - Page type and URL
   - User context (authenticated, guest, customer ID)
   - Products being viewed (if applicable)
   - Cart contents (if applicable)

3. **Build the request** with appropriate events:

```javascript
const monetateRequest = {
  channel: "a-{accountId}/p/{domain}",
  // Include for returning visitors
  monetateId: storedMonetateId || undefined,
  // Include for authenticated users
  customerId: user?.id || undefined,
  events: [
    // Always include page context
    {
      eventType: "monetate:context:PageView",
      url: window.location.href,
      pageType: "product" // home, index, product, cart, checkout, purchase
    },
    // Include user agent for analytics
    {
      eventType: "monetate:context:UserAgent",
      userAgent: navigator.userAgent
    },
    // Request decisions
    {
      eventType: "monetate:decision:DecisionRequest",
      requestId: crypto.randomUUID(),
      includeReporting: true
    }
  ]
};
```

4. **Add context events** based on page type:

**Product Page:**
```javascript
{
  eventType: "monetate:context:ProductDetailView",
  products: [{ productId: "PROD-123", sku: "SKU-456" }]
}
```

**Category/Search Page:**
```javascript
{
  eventType: "monetate:context:ProductThumbnailView",
  products: ["PROD-1", "PROD-2", "PROD-3"]
}
```

**Cart Page:**
```javascript
{
  eventType: "monetate:context:Cart",
  cartLines: [
    { sku: "SKU-123", pid: "PROD-123", quantity: 2, value: "49.99", currency: "USD" }
  ]
}
```

5. **Generate fetch implementation**:

```typescript
interface MonetateResponse {
  monetateId: string;
  actions: Array<{
    actionId: string;
    actionType: string;
    component: string;
    json: Record<string, unknown>;
  }>;
}

async function getMonetateDecisions(request: MonetateRequest): Promise<MonetateResponse> {
  const response = await fetch(
    `https://engine.monetate.net/api/engine/v1/decide/${RETAILER_SHORTNAME}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain' },
      body: JSON.stringify(request)
    }
  );

  if (!response.ok) {
    throw new Error(`Monetate API error: ${response.status}`);
  }

  return response.json();
}
```

6. **Include response handling**:

```typescript
const { monetateId, actions } = await getMonetateDecisions(request);

// Store monetateId for subsequent requests
sessionStorage.setItem('monetateId', monetateId);

// Process actions by component
const heroAction = actions.find(a => a.component === 'hero-banner');
if (heroAction) {
  renderHero(heroAction.json);
}

// Track impressions when content renders
await reportImpressions(actions.map(a => a.actionId));
```

## Examples

- `/monetate-engine product page recommendations` - Build request for PDP
- `/monetate-engine homepage personalization` - Build homepage request
- `/monetate-engine react integration` - Full React hook implementation
- `/monetate-engine server-side rendering` - SSR implementation pattern
