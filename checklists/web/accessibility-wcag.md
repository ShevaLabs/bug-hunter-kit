# WCAG 2.1 AA Compliance Checklist

## Perceivable

### 1.1 Text Alternatives
- [ ] All images have meaningful alt text
- [ ] Decorative images have empty alt=""
- [ ] Complex images (charts) have detailed descriptions
- [ ] CAPTCHA has audio alternative
- [ ] Icons have aria-label or visible text

### 1.2 Time-based Media
- [ ] Videos have captions (synchronized)
- [ ] Videos have transcripts
- [ ] Audio has text transcript
- [ ] No auto-playing audio (or can be stopped)

### 1.3 Adaptable
- [ ] Content order logical without CSS
- [ ] Form labels programmatically associated
- [ ] Tables have proper headers (scope/headers)
- [ ] No information conveyed by color alone
- [ ] Responsive zoom to 400% without horizontal scroll

### 1.4 Distinguishable
- [ ] Color contrast ≥ 4.5:1 for normal text
- [ ] Color contrast ≥ 3:1 for large text (18pt+)
- [ ] Color contrast ≥ 3:1 for UI components
- [ ] Text can be resized to 200% without assistive tech
- [ ] Images of text avoided (except logos)
- [ ] No images of text for conveying information

## Operable

### 2.1 Keyboard Accessible
- [ ] All functionality available via keyboard
- [ ] No keyboard traps
- [ ] Tab order logical and visible
- [ ] Skip links present for repetitive content
- [ ] Custom controls keyboard operable

### 2.2 Enough Time
- [ ] No auto-refresh without warning
- [ ] Session timeout warning (&gt; 20 seconds to extend)
- [ ] Moving content can be paused/stopped
- [ ] No interruptions (or can be suppressed)

### 2.3 Seizures and Physical Reactions
- [ ] No content flashes &gt; 3 times per second
- [ ] No red flashing (saturated red)

### 2.4 Navigable
- [ ] Page titles describe content
- [ ] Focus order preserves meaning
- [ ] Link purpose clear from text (or aria-label)
- [ ] Multiple ways to find pages (search, nav, sitemap)
- [ ] Headings hierarchical (h1→h2→h3, no skips)
- [ ] Focus visible on all interactive elements

### 2.5 Input Modalities
- [ ] Touch targets ≥ 44×44px (recommended)
- [ ] Gestures have single-pointer alternatives
- [ ] Down-events don't trigger actions (up-event does)
- [ ] Motion actuation can be disabled
- [ ] No accidental activation (undo available)

## Understandable

### 3.1 Readable
- [ ] HTML lang attribute set
- [ ] Language changes marked (lang attribute)
- [ ] Unusual words defined (or glossary)
- [ ] Abbreviations expanded on first use

### 3.2 Predictable
- [ ] Navigation consistent across pages
- [ ] Components with same function consistent
- [ ] Context changes only on user request
- [ ] No auto-submit on focus change

### 3.3 Input Assistance
- [ ] Error identification clear (icon + text)
- [ ] Error suggestions provided
- [ ] Labels/instructions visible
- [ ] Error prevention for legal/financial data (review/confirm)

## Robust

### 4.1 Compatible
- [ ] Valid HTML (no parsing errors)
- [ ] Name, role, value available to assistive tech
- [ ] Status messages announced (aria-live)
- [ ] Custom controls have ARIA attributes

## Screen Reader Testing

| Screen Reader | Browser | Test |
|---------------|---------|------|
| NVDA | Chrome | Primary Windows combo |
| JAWS | Chrome | Enterprise standard |
| VoiceOver | Safari | macOS/iOS |
| TalkBack | Chrome | Android |

### Key Test Scenarios
- [ ] Page title announced on load
- [ ] Heading navigation (H key in NVDA/VoiceOver rotor)
- [ ] Form field labels announced with fields
- [ ] Error messages announced immediately
- [ ] Dynamic content updates announced (aria-live)
- [ ] Modal dialogs trap focus and announce
- [ ] Data table headers announced with cells

## Automated vs. Manual

| Check | Automated | Manual |
|-------|-----------|--------|
| Color contrast | ✅ axe, Lighthouse | |
| Alt text presence | ✅ | ✅ Meaningfulness |
| Keyboard navigation | | ✅ Required |
| Screen reader flow | | ✅ Required |
| Focus management | | ✅ Required |
| Heading structure | ✅ | ✅ Logical order |

## Tools

- **axe DevTools** (browser extension)
- **Lighthouse** (Chrome DevTools)
- **WAVE** (WebAIM)
- **NVDA** (free screen reader)
- **VoiceOver** (built-in macOS/iOS)