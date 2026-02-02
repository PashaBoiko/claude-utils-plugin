# /monetate-action - Custom Action Builder

Generate Monetate custom JavaScript actions for A/B tests and personalization.

## Usage

```
/monetate-action <action-type> [target-element]
```

## Instructions

When the user invokes this skill:

1. **Identify the action type**:
   - Banner/Hero modification
   - Product badge insertion
   - Promo bar/ribbon
   - Modal/popup
   - Content swap
   - Style changes
   - Form modification
   - Navigation changes

2. **Generate action code** following best practices:

### Base Action Template
```javascript
(function() {
  'use strict';

  // Configuration
  var CONFIG = {
    targetSelector: '.target-element',
    pollTimeout: 5000,
    pollInterval: 50
  };

  // Prevent duplicate execution
  if (document.querySelector('[data-monetate-action="action-name"]')) {
    return;
  }

  // Element polling utility
  function waitForElement(selector, callback) {
    var startTime = Date.now();
    var interval = setInterval(function() {
      var element = document.querySelector(selector);
      if (element) {
        clearInterval(interval);
        callback(element);
      } else if (Date.now() - startTime > CONFIG.pollTimeout) {
        clearInterval(interval);
        console.warn('Monetate: Element not found - ' + selector);
      }
    }, CONFIG.pollInterval);
  }

  // Main action logic
  function applyAction(targetElement) {
    // Mark as processed
    targetElement.setAttribute('data-monetate-action', 'action-name');

    // Your modification code here
  }

  // Initialize
  waitForElement(CONFIG.targetSelector, applyAction);
})();
```

### Banner/Hero Modification
```javascript
(function() {
  'use strict';

  function waitForElement(selector, callback, timeout) {
    var start = Date.now();
    var interval = setInterval(function() {
      var el = document.querySelector(selector);
      if (el) {
        clearInterval(interval);
        callback(el);
      } else if (Date.now() - start > (timeout || 5000)) {
        clearInterval(interval);
      }
    }, 50);
  }

  waitForElement('.hero-banner', function(banner) {
    if (banner.dataset.monetateModified) return;
    banner.dataset.monetateModified = 'true';

    // Update hero content
    var heading = banner.querySelector('h1');
    if (heading) {
      heading.textContent = 'New Personalized Headline';
    }

    // Update CTA
    var cta = banner.querySelector('.cta-button');
    if (cta) {
      cta.textContent = 'Shop Now';
      cta.href = '/personalized-landing';
    }

    // Update background
    banner.style.backgroundImage = 'url(/images/personalized-hero.jpg)';
  });
})();
```

### Promo Bar Insertion
```javascript
(function() {
  'use strict';

  if (document.querySelector('.monetate-promo-bar')) return;

  var promoBar = document.createElement('div');
  promoBar.className = 'monetate-promo-bar';
  promoBar.innerHTML = [
    '<div style="background:#FF5722;color:#fff;text-align:center;padding:10px;font-weight:bold;">',
    '🎉 Limited Time: Free Shipping on Orders $50+ | Code: FREESHIP',
    '<button onclick="this.parentElement.remove()" style="margin-left:20px;background:none;border:none;color:#fff;cursor:pointer;font-size:16px;">✕</button>',
    '</div>'
  ].join('');

  document.body.insertBefore(promoBar, document.body.firstChild);
})();
```

### Product Badge
```javascript
(function() {
  'use strict';

  function addBadge(productCard, badgeText, badgeColor) {
    if (productCard.querySelector('.monetate-badge')) return;

    var badge = document.createElement('span');
    badge.className = 'monetate-badge';
    badge.textContent = badgeText;
    badge.style.cssText = [
      'position:absolute',
      'top:10px',
      'left:10px',
      'background:' + (badgeColor || '#E53935'),
      'color:#fff',
      'padding:4px 8px',
      'font-size:12px',
      'font-weight:bold',
      'border-radius:4px',
      'z-index:10'
    ].join(';');

    productCard.style.position = 'relative';
    productCard.appendChild(badge);
  }

  // Apply to specific products
  var targetProducts = ['PROD-001', 'PROD-002', 'PROD-003'];

  document.querySelectorAll('[data-product-id]').forEach(function(card) {
    if (targetProducts.includes(card.dataset.productId)) {
      addBadge(card, 'SALE', '#E53935');
    }
  });
})();
```

### Modal/Popup
```javascript
(function() {
  'use strict';

  // Check if already shown this session
  if (sessionStorage.getItem('monetate-modal-shown')) return;

  // Delay before showing
  setTimeout(function() {
    var overlay = document.createElement('div');
    overlay.id = 'monetate-modal-overlay';
    overlay.style.cssText = [
      'position:fixed',
      'top:0',
      'left:0',
      'width:100%',
      'height:100%',
      'background:rgba(0,0,0,0.5)',
      'display:flex',
      'align-items:center',
      'justify-content:center',
      'z-index:9999'
    ].join(';');

    overlay.innerHTML = [
      '<div style="background:#fff;padding:30px;border-radius:8px;max-width:400px;text-align:center;">',
      '<h2>Get 15% Off</h2>',
      '<p>Subscribe to our newsletter and get 15% off your first order!</p>',
      '<input type="email" placeholder="Enter your email" style="width:100%;padding:10px;margin:10px 0;border:1px solid #ccc;border-radius:4px;">',
      '<button id="monetate-modal-submit" style="width:100%;padding:10px;background:#1976D2;color:#fff;border:none;border-radius:4px;cursor:pointer;">Subscribe</button>',
      '<button id="monetate-modal-close" style="margin-top:10px;background:none;border:none;color:#666;cursor:pointer;">No thanks</button>',
      '</div>'
    ].join('');

    document.body.appendChild(overlay);

    // Close handlers
    document.getElementById('monetate-modal-close').onclick = function() {
      overlay.remove();
      sessionStorage.setItem('monetate-modal-shown', 'true');
    };

    overlay.onclick = function(e) {
      if (e.target === overlay) {
        overlay.remove();
        sessionStorage.setItem('monetate-modal-shown', 'true');
      }
    };
  }, 3000); // Show after 3 seconds
})();
```

### Content A/B Test
```javascript
(function() {
  'use strict';

  function waitForElement(selector, callback) {
    var interval = setInterval(function() {
      var el = document.querySelector(selector);
      if (el) {
        clearInterval(interval);
        callback(el);
      }
    }, 50);
    setTimeout(function() { clearInterval(interval); }, 5000);
  }

  // Variant B content
  var variantContent = {
    headline: 'Discover Your Perfect Style',
    subheadline: 'Curated collections just for you',
    ctaText: 'Start Exploring',
    ctaUrl: '/collections/personalized'
  };

  waitForElement('.hero-section', function(hero) {
    var h1 = hero.querySelector('h1');
    var subtitle = hero.querySelector('.subtitle');
    var cta = hero.querySelector('.cta-button');

    if (h1) h1.textContent = variantContent.headline;
    if (subtitle) subtitle.textContent = variantContent.subheadline;
    if (cta) {
      cta.textContent = variantContent.ctaText;
      cta.href = variantContent.ctaUrl;
    }

    // Track variant exposure
    window.monetateQ = window.monetateQ || [];
    window.monetateQ.push(["setCustomVariables", { "heroVariant": "B" }]);
    window.monetateQ.push(["trackData"]);
  });
})();
```

## Action Checklist

- [ ] Wrapped in IIFE to avoid global scope pollution
- [ ] Duplicate execution prevention included
- [ ] Element polling with timeout for dynamic content
- [ ] Styles use inline or namespaced classes
- [ ] Event listeners properly scoped
- [ ] No console.log statements (use console.warn for errors only)
- [ ] Accessibility considered (focus management, ARIA)
- [ ] Mobile responsive if applicable

## Examples

- `/monetate-action banner swap for .hero` - Replace hero content
- `/monetate-action promo bar free shipping` - Add promo announcement
- `/monetate-action exit intent popup` - Show modal on exit
- `/monetate-action product badges for sale items` - Add sale badges
