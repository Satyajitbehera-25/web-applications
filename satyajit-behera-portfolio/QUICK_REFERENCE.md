# Quick Reference - Responsive Breakpoints

## 📱 Device Breakpoints

| Device Type | Width Range | Layout Changes |
|-------------|-------------|----------------|
| **Extra Small Mobile** | ≤360px | Minimal spacing, smallest fonts |
| **Small Mobile** | 361px - 480px | Single column, touch-optimized |
| **Mobile** | 481px - 768px | Single/two columns, hamburger menu |
| **Tablet** | 769px - 968px | Two columns, transitional layout |
| **Desktop** | 969px - 1024px | Multi-column, full navigation |
| **Large Desktop** | 1025px - 1400px | Optimal viewing experience |
| **Extra Large** | >1400px | Maximum width container (1320px) |

## 🎯 Key Features by Device

### Mobile (≤480px)
- ✅ Hamburger menu
- ✅ Single column layout
- ✅ Stacked cards
- ✅ Full-width buttons
- ✅ Minimum 44px touch targets
- ✅ Reduced animations
- ✅ No parallax effects

### Tablet (481px - 968px)
- ✅ Hamburger menu
- ✅ Two-column grids
- ✅ Medium-sized images
- ✅ Balanced spacing
- ✅ Touch-optimized

### Desktop (>968px)
- ✅ Full navigation bar
- ✅ Multi-column layouts
- ✅ Hover effects active
- ✅ Parallax effects
- ✅ Optimal spacing

## 🔤 Typography Scale

```css
/* Hero Title */
clamp(32px, 6vw, 64px)
Mobile: 32px → Desktop: 64px

/* Section Titles */
clamp(32px, 6vw, 48px)
Mobile: 32px → Desktop: 48px

/* Card Titles */
clamp(20px, 3vw, 24px)
Mobile: 20px → Desktop: 24px

/* Body Text */
clamp(14px, 2vw, 16px)
Mobile: 14px → Desktop: 16px

/* Small Text */
clamp(12px, 1.8vw, 14px)
Mobile: 12px → Desktop: 14px
```

## 🎨 Spacing Scale

```css
/* Section Padding */
clamp(60px, 10vw, 100px)
Mobile: 60px → Desktop: 100px

/* Container Padding */
clamp(15px, 2vw, 20px)
Mobile: 15px → Desktop: 20px

/* Gap Between Items */
clamp(20px, 3vw, 30px)
Mobile: 20px → Desktop: 30px
```

## 📏 Component Sizes

### Buttons
```css
padding: clamp(12px, 2vw, 15px) clamp(25px, 4vw, 35px);
font-size: clamp(14px, 2vw, 16px);
```

### Icons
```css
/* Service Icons */
font-size: clamp(36px, 6vw, 48px);

/* Social Icons */
font-size: clamp(18px, 3vw, 20px);

/* Touch Targets */
width/height: clamp(40px, 7vw, 50px);
```

### Images
```css
/* Hero Image */
max-width: 500px (desktop)
max-width: 400px (tablet)
max-width: 350px (mobile)

/* Portfolio Images */
height: clamp(250px, 30vw, 300px);
```

## 🎬 Animation Control

### Desktop Only
- Parallax scrolling
- Complex hover effects
- Cursor trailing

### All Devices
- Fade-in animations
- Slide-in effects
- Button hover (touch: tap)
- Menu transitions

### Disabled for Users
```css
@media (prefers-reduced-motion: reduce) {
    /* All animations minimal */
}
```

## 📊 Grid Configurations

### Services Grid
```css
/* Desktop: 3 columns */
/* Tablet: 2 columns */
/* Mobile: 1 column */
repeat(auto-fit, minmax(min(300px, 100%), 1fr))
```

### Skills Grid
```css
/* Desktop: 3 columns */
/* Tablet: 2 columns */
/* Mobile: 1 column */
repeat(auto-fit, minmax(min(350px, 100%), 1fr))
```

### Portfolio Grid
```css
/* Desktop: 3 columns */
/* Tablet: 2 columns */
/* Mobile: 1 column */
repeat(auto-fit, minmax(min(320px, 100%), 1fr))
```

## 🔍 Testing Checklist

### Viewport Sizes to Test
- [ ] 320px (iPhone SE)
- [ ] 375px (iPhone 12 Mini)
- [ ] 390px (iPhone 13/14)
- [ ] 414px (iPhone Plus)
- [ ] 768px (iPad Portrait)
- [ ] 1024px (iPad Landscape)
- [ ] 1366px (Laptop)
- [ ] 1920px (Desktop)

### Features to Test
- [ ] Navigation menu works
- [ ] All images load correctly
- [ ] Text is readable
- [ ] Buttons are tappable
- [ ] Forms are usable
- [ ] No horizontal scroll
- [ ] Animations perform well
- [ ] Links are accessible

### Orientation Testing
- [ ] Portrait mode
- [ ] Landscape mode
- [ ] Rotation handling

## 💡 Pro Tips

1. **Use Chrome DevTools Device Mode**
   - Press `Cmd/Ctrl + Shift + M`
   - Select device presets
   - Toggle responsive mode

2. **Test on Real Devices**
   - Nothing beats actual device testing
   - Borrow devices or use testing labs

3. **Use Responsive Design Checker**
   - Online tools for quick checks
   - Screenshot across devices

4. **Watch for These Issues**
   - Horizontal scrolling
   - Text too small to read
   - Touch targets too small
   - Images not loading
   - Broken layouts

## 🎯 Performance Targets

| Metric | Mobile | Desktop |
|--------|--------|---------|
| **Load Time** | <3s | <2s |
| **First Paint** | <1.5s | <1s |
| **Interactive** | <3.5s | <2.5s |
| **Layout Shift** | <0.1 | <0.05 |

## 🔧 Debug Commands

### Check Viewport
```javascript
console.log(window.innerWidth);
console.log(window.innerHeight);
```

### Check if Mobile Menu Active
```javascript
console.log(document.querySelector('.nav-links').classList.contains('active'));
```

### Force Mobile View
```javascript
// In DevTools console
document.body.style.width = '375px';
```

---

**Quick Tip:** Save this file for reference when making future updates!
