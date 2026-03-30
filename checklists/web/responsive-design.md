# Responsive Design Testing Checklist

## Breakpoint Matrix

| Breakpoint | Width | Target Devices | Priority |
|------------|-------|----------------|----------|
| Mobile S | 320px | iPhone SE, small Android | P1 |
| Mobile M | 375px | iPhone 14, Pixel 7 | P0 |
| Mobile L | 425px | iPhone 14 Pro Max | P0 |
| Tablet | 768px | iPad Mini, Surface Go | P1 |
| Laptop | 1024px | iPad Pro, small laptops | P1 |
| Desktop | 1440px | MacBook Pro 14" | P0 |
| Large Desktop | 1920px+ | External monitors | P1 |

## Layout & Grid

- [ ] CSS Grid/Flexbox renders consistently across browsers
- [ ] Container queries work (if used) with polyfill fallback
- [ ] Sidebar navigation collapses to hamburger &lt; 768px
- [ ] Multi-column layouts stack to single column appropriately
- [ ] Tables convert to cards/horizontal scroll &lt; 768px
- [ ] Images maintain aspect ratio (object-fit: cover/contain)
- [ ] No horizontal scroll at any breakpoint (except intentional)

## Typography

- [ ] Font sizes scale appropriately (clamp() or media queries)
- [ ] Line length optimal (45-75 characters per line)
- [ ] Heading hierarchy preserved at all sizes
- [ ] Touch targets for links ≥ 44×44px (WCAG 2.5.5)
- [ ] Text remains readable at 200% browser zoom
- [ ] No text truncation without ellipsis indication

## Navigation Patterns

| Pattern | Desktop | Tablet | Mobile |
|---------|---------|--------|--------|
| Horizontal nav | ✅ | ✅ | → Hamburger |
| Vertical sidebar | ✅ | → Collapsible | → Hidden |
| Mega menu | ✅ | → Standard dropdown | → Drill-down |
| Sticky header | ✅ | ✅ (condensed) | ✅ (minimal) |

## Images & Media

- [ ] Responsive images (srcset/sizes) loading correct resolution
- [ ] WebP format with JPEG fallback
- [ ] Lazy loading below the fold
- [ ] Art direction (picture element) for crop variations
- [ ] Video maintains 16:9 ratio or appropriate alternative
- [ ] Embeds (YouTube/maps) responsive containers
- [ ] LCP image prioritized (fetchpriority="high")

## Forms & Inputs

- [ ] Input fields full width on mobile
- [ ] Date picker native on mobile (type="date")
- [ ] Dropdowns use native select on mobile
- [ ] Multi-step forms show progress indicator
- [ ] Error messages visible without scroll
- [ ] File upload works on mobile (camera/gallery access)
- [ ] Autofill works correctly (name, email, address, credit card)

## Touch vs. Mouse

- [ ] Hover states have touch alternatives (:hover + @media hover)
- [ ] Dropdowns click/tap to open (not just hover)
- [ ] Drag interactions work with touch (sliders, carousels)
- [ ] No reliance on right-click functionality
- [ ] Pinch-to-zoom not disabled (unless specific reason)

## Performance

- [ ] Mobile CSS/JS payload &lt; 200KB (gzipped)
- [ ] Critical CSS inlined
- [ ] No layout shift during load (CLS &lt; 0.1)
- [ ] Images lazy-loaded except LCP
- [ ] Font display: swap for custom fonts

## Device-Specific Issues

| Issue | Check |
|-------|-------|
| iOS 100vh bug | Use -webkit-fill-available or JS solution |
| Safari bottom bar | Content not hidden behind toolbar |
| Android keyboard | Input fields scroll into view |
| Notch/safe areas | CSS env(safe-area-inset-*) used |
| Foldable devices | Content adapts to folded/unfolded |

## Testing Tools

- [ ] Chrome DevTools Device Mode (all breakpoints)
- [ ] Firefox Responsive Design Mode
- [ ] Safari Web Inspector (iOS simulation)
- [ ] Actual device testing (minimum 3 physical devices)
- [ ] BrowserStack/LambdaTest for edge cases
- [ ] Lighthouse mobile audit ≥ 90 score