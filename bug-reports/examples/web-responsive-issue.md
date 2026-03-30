# BUG-2026-003: Checkout Form Layout Breaks on Tablet Landscape Mode

## Basic Information
| Field | Value |
|-------|-------|
| **ID** | BUG-2026-003 |
| **Severity** | High |
| **Priority** | P1 |
| **Environment** | Production |
| **Reported By** | Sheva Ma |
| **Date** | 2026-03-15 |

## Device & Environment
| Attribute | Details |
|-----------|---------|
| Device | iPad Air (5th generation) |
| OS | iPadOS 17.3.1 |
| Browser | Safari 17.3 |
| Screen Resolution | 2360 x 1640 (landscape) |
| Viewport | 1180 x 820 CSS pixels |
| Browser Zoom | 100% |
| Touch/Pointer | Touch + Apple Pencil |

## Description
Checkout page form fields overflow container boundaries in landscape orientation on tablets (820-1024px width range), causing "Place Order" button to be inaccessible without zooming out. Affects 12% of tablet traffic per analytics.

## Steps to Reproduce
1. Navigate to any product page on iPad in **portrait** mode
2. Add item to cart
3. Proceed to checkout
4. Rotate device to **landscape** mode
5. Scroll to payment form section
6. Observe form field alignment

## Expected Result
- Form fields remain within `.checkout-container` (max-width: 600px, centered)
- "Place Order" button visible without horizontal scroll
- No content overflow on x-axis

## Actual Result
- `.payment-form` width exceeds container by ~40px
- Horizontal scrollbar appears at bottom
- "Place Order" button positioned 20px outside viewport
- Users must pinch-zoom to 85% to access button

## Visual Evidence

**Screenshot:** [checkout-ipad-landscape-overflow.png]()

**CSS Inspector Analysis:**
```css
/* Problematic rule found in checkout.css:568 */
.payment-form {
    width: 100%;
    padding: 24px; /* 100% + 48px total padding exceeds container */
    box-sizing: content-box; /* Default, not border-box */
}

/* Container constraint */
.checkout-container {
    max-width: 600px;
    padding: 0 16px;
}
```
## Additional Context
- **First reported:** v3.2.0 (CSS refactoring in checkout flow)
- **Analytics impact:** 12% of sessions, 3.2% cart abandonment increase
- **Workaround:** Rotate to portrait mode to complete checkout
- **Related:** Similar issue likely in account settings form (same CSS component)