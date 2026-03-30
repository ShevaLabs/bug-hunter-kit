# Cross-Browser Testing Checklist

## Browser Matrix

| Browser | Version | OS | Priority |
|---------|---------|-----|----------|
| Chrome | Latest, Latest-1 | Windows 11, macOS | P0 |
| Firefox | Latest, Latest-1 | Windows 11, macOS | P0 |
| Safari | Latest, Latest-1 | macOS, iOS | P0 |
| Edge | Latest | Windows 11 | P1 |
| Chrome | Latest | Android 14 | P1 |
| Safari | Latest | iOS 17 | P1 |

## Functional Testing

### Core Flows (Test on all P0 browsers)
- [ ] User registration / login
- [ ] Primary user journey (e.g., checkout, content creation)
- [ ] Form submissions with validation
- [ ] File uploads (if applicable)
- [ ] Payment processing (if applicable)
- [ ] Search functionality
- [ ] Filtering and sorting

### Browser-Specific Features
- [ ] Autofill behavior (Chrome vs Safari differences)
- [ ] Password manager integration
- [ ] Browser back/forward button handling
- [ ] Bookmark functionality
- [ ] Print stylesheets (@media print)

## Visual Regression

### Layout
- [ ] Grid/Flexbox rendering consistency
- [ ] Font rendering (weight, anti-aliasing)
- [ ] Image loading and optimization (WebP support)
- [ ] SVG rendering
- [ ] CSS animations performance

### Responsive Breakpoints
| Breakpoint | Width | Devices to Check |
|------------|-------|------------------|
| Mobile S | 320px | iPhone SE |
| Mobile M | 375px | iPhone 14 |
| Mobile L | 425px | iPhone 14 Pro Max |
| Tablet | 768px | iPad Mini |
| Laptop | 1024px | iPad Pro |
| Desktop | 1440px+ | MacBook Pro |

## JavaScript Functionality
- [ ] ES6+ feature support (check for polyfills needed)
- [ ] LocalStorage / SessionStorage behavior
- [ ] Fetch API / XMLHttpRequest
- [ ] WebSocket connections
- [ ] Service Workers (PWA features)
- [ ] Console error-free loading

## Security
- [ ] HTTPS enforcement
- [ ] Mixed content warnings
- [ ] CORS policy handling
- [ ] Content Security Policy compliance

## Performance
- [ ] First Contentful Paint &lt; 1.8s
- [ ] Largest Contentful Paint &lt; 2.5s
- [ ] Time to Interactive &lt; 3.8s
- [ ] Cumulative Layout Shift &lt; 0.1