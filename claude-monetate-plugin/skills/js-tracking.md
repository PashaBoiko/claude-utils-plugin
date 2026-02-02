# /monetate-tracking - JavaScript Tracking Implementation

Generate Monetate JavaScript API tracking code for your website.

## Usage

```
/monetate-tracking <page-type> [options]
```

## Instructions

When the user invokes this skill:

1. **Identify the page type**:
   - Home page
   - Category/Index page
   - Product detail page (PDP)
   - Cart page
   - Checkout page
   - Purchase confirmation
   - Search results
   - Account pages

2. **Generate the tracking code**:

### Base Template (All Pages)
```javascript
// Initialize Monetate data layer
window.monetateQ = window.monetateQ || [];

// Set page type
window.monetateQ.push(["setPageType", "{pageType}"]);
```

### Home Page
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "home"]);

// Optional: Featured products
window.monetateQ.push(["addProducts", [
  // Product IDs shown on homepage
]]);

window.monetateQ.push(["trackData"]);
```

### Category/Index Page
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "index"]);

// Categories being viewed
window.monetateQ.push(["addCategories", [
  "Electronics", "Computers"
]]);

// Products displayed (up to 50)
window.monetateQ.push(["addProducts", [
  "PROD-001", "PROD-002", "PROD-003"
]]);

window.monetateQ.push(["trackData"]);
```

### Product Detail Page (PDP)
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "product"]);

// Product being viewed
window.monetateQ.push(["addProductDetails", [{
  productId: "{productId}",      // Required - matches catalog
  sku: "{sku}"                    // Optional - specific variant
}]]);

// Breadcrumb trail
window.monetateQ.push(["addBreadcrumbs", [
  "Home", "Electronics", "Laptops", "Gaming Laptops"
]]);

window.monetateQ.push(["trackData"]);
```

### Cart Page
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "cart"]);

// Current cart contents
window.monetateQ.push(["addCartRows", [
  {
    productId: "PROD-001",
    sku: "SKU-001-BLK-M",
    quantity: 2,
    unitPrice: "49.99",
    currency: "USD"              // Required for non-USD
  }
]]);

window.monetateQ.push(["trackData"]);
```

### Checkout Page
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "checkout"]);

// Include cart for checkout personalization
window.monetateQ.push(["addCartRows", [
  {
    productId: "PROD-001",
    quantity: 2,
    unitPrice: "49.99",
    currency: "USD"
  }
]]);

window.monetateQ.push(["trackData"]);
```

### Purchase Confirmation
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "purchase"]);

// Transaction details
window.monetateQ.push(["addPurchaseRows", [
  {
    purchaseId: "{orderId}",      // Unique order ID
    productId: "PROD-001",
    sku: "SKU-001-BLK-M",
    quantity: 2,
    unitPrice: "49.99",
    currency: "USD"
  }
]]);

window.monetateQ.push(["trackData"]);
```

### Search Results
```javascript
window.monetateQ = window.monetateQ || [];
window.monetateQ.push(["setPageType", "search"]);

// Search query data
window.monetateQ.push(["addSearch", {
  searchTerm: "{searchQuery}",
  searchResults: {resultCount}
}]);

// Products in results
window.monetateQ.push(["addProducts", [
  "PROD-001", "PROD-002", "PROD-003"
]]);

window.monetateQ.push(["trackData"]);
```

3. **Add custom variables** if needed:
```javascript
// User segmentation data
window.monetateQ.push(["setCustomVariables", {
  membershipTier: "gold",
  isLoggedIn: "true",
  userType: "returning"
}]);
```

4. **Add custom events** for interactions:
```javascript
// Track custom events
window.monetateQ.push(["trackEvent", ["add_to_wishlist"]]);
window.monetateQ.push(["trackEvent", ["quick_view_opened"]]);
```

5. **SPA retracking** for single-page apps:
```javascript
// Call on route change
function retrackMonetate(pageType, pageData) {
  window.monetateQ = window.monetateQ || [];
  window.monetateQ.push(["setPageType", pageType]);

  if (pageData.products) {
    window.monetateQ.push(["addProductDetails", pageData.products]);
  }

  window.monetateQ.push(["trackData"]);
}
```

## Examples

- `/monetate-tracking product page` - Generate PDP tracking
- `/monetate-tracking cart with currency EUR` - Cart tracking for EU site
- `/monetate-tracking full implementation` - Complete site tracking
- `/monetate-tracking react` - React/SPA implementation
