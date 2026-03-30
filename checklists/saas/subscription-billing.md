# SaaS Subscription & Billing Testing Checklist

## User Subscription Lifecycle

### Trial Period
- [ ] Trial signup with valid credit card
- [ ] Trial signup with invalid/expired card (error handling)
- [ ] Trial expiration notification (7 days, 1 day, day-of)
- [ ] Trial-to-paid conversion at expiration
- [ ] Trial cancellation before expiration
- [ ] Feature restrictions during trial (paywall behavior)

### Subscription Plans
- [ ] Plan selection and comparison display
- [ ] Monthly vs Annual pricing display
- [ ] Currency localization (if multi-region)
- [ ] Tax calculation (VAT, sales tax)
- [ ] Discount code / coupon application
- [ ] Proration calculations for mid-cycle changes

### Payment Processing
- [ ] Successful payment with different card types (Visa, MC, Amex)
- [ ] 3D Secure authentication flow
- [ ] Payment failure handling (insufficient funds)
- [ ] Retry logic for failed payments (dunning)
- [ ] Invoice generation and email delivery
- [ ] Receipt PDF generation

### Plan Changes
- [ ] Upgrade (immediate effect, proration)
- [ ] Downgrade (end of cycle effect)
- [ ] Same-plan change (e.g., monthly → annual)
- [ ] Feature access updates after change
- [ ] Billing date adjustments

### Cancellation
- [ ] Self-service cancellation flow
- [ ] Cancellation survey/reason collection
- [ ] Grace period access (paid until period end)
- [ ] Immediate cancellation option (with refund policy)
- [ ] Data retention after cancellation
- [ ] Account reactivation flow

## Admin/Backend

### Subscription Management
- [ ] Admin override: Extend trial
- [ ] Admin override: Apply discount
- [ ] Admin override: Cancel/refund
- [ ] Subscription status dashboard accuracy
- [ ] MRR/ARR calculations

### Webhook Handling
- [ ] Payment succeeded (Stripe/PayPal/Braintree)
- [ ] Payment failed
- [ ] Subscription canceled
- [ ] Dispute/chargeback received
- [ ] Webhook signature verification
- [ ] Webhook retry logic for failed endpoints

## Edge Cases
- [ ] Simultaneous subscription changes (race conditions)
- [ ] Timezone edge cases (billing at midnight)
- [ ] Leap year subscription calculations
- [ ] Failed payment after multiple retries → auto-cancel
- [ ] Payment method update mid-cycle
- [ ] Multiple subscriptions per account (if supported)