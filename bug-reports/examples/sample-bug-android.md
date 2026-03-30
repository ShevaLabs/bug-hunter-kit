# BUG-2026-03-015: Payment Screen Crashes on Rotation

## Basic Information
| Field | Value |
|-------|-------|
| **ID** | BUG-2026-03-015 |
| **Severity** | Critical |
| **Priority** | P0 |
| **Environment** | Production |
| **Reported By** | Sheva Ma |
| **Date** | 2026-03-28 |

## Device & Environment
| Attribute | Details |
|-----------|---------|
| Device Model | Google Pixel 7 |
| OS Version | Android 14 (AP1A.240305.019.A1) |
| App Version | v3.2.0 (Build 4521) |
| Screen Resolution | 2400 x 1080 |
| Network | Wi-Fi (Stable, 100Mbps) |
| Battery Level | 67% |

## Description
App crashes when user rotates device from portrait to landscape on the payment confirmation screen, resulting in lost transaction data.

## Steps to Reproduce
1. Add items to cart and proceed to checkout
2. Select payment method (Credit Card)
3. Enter valid card details on payment screen
4. While on "Confirm Payment" button, rotate device to landscape
5. **Crash occurs**

## Expected Result
Screen should adapt to landscape layout preserving all entered payment data.

## Actual Result
App force closes. Upon relaunch, cart is empty and transaction is not completed.

## Evidence
- **Screen Recording:** [payment-crash-rotation.mp4]("#")
- **Logcat:**
FATAL EXCEPTION: main
Process: com.example.app, PID: 28471
java.lang.RuntimeException: Unable to start activity
ComponentInfo{...PaymentActivity}:
java.lang.NullPointerException: Attempt to invoke virtual method
'void android.widget.TextView.setText(java.lang.CharSequence)' on a null object reference
at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3782)
at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3922)
Caused by: java.lang.NullPointerException: Attempt to invoke virtual method...
at com.example.app.PaymentActivity.onCreate(PaymentActivity.java:142)

## Additional Context
- **Frequency:** 100% reproducible
- **First occurrence:** v3.2.0 (not present in v3.1.8)
- **Affected users:** All Android devices tested (Pixel 7, Samsung S23, Xiaomi 13)
- **Workaround:** Lock screen rotation before entering payment screen

## Related Issues
- JIRA-4421: Screen rotation handling in checkout flow