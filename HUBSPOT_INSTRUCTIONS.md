# HubSpot Integration Instructions

This landing page has been split into separate files for easy integration with HubSpot.

## Files Overview

1. **index.html** - Complete standalone HTML file (use this for standalone landing pages)
2. **styles.css** - All CSS styles (use this for HubSpot modules)
3. **content.html** - HTML content only (use this for HubSpot modules)

---

## Option 1: Standalone HubSpot Landing Page (Easiest)

**Best for:** Creating a new landing page from scratch

### Steps:
1. Go to **Marketing → Landing Pages → Create**
2. Select **Create a blank template**
3. Click **Actions → Edit HTML**
4. Copy and paste the **entire `index.html` file** into the editor
5. Save and preview

✅ This will work immediately as-is!

---

## Option 2: HubSpot Custom Module or Existing Page

**Best for:** Adding this to an existing page or creating a reusable module

### Steps:

#### 1. Add Google Fonts
First, add this to your page `<head>` section (in HubSpot settings):

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Sora:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
```

#### 2. Add CSS Styles
- Open **`styles.css`**
- Copy the entire contents
- Paste into HubSpot's **CSS section** or **Custom CSS field**

#### 3. Add HTML Content
- Open **`content.html`**
- Copy the entire contents
- Paste into HubSpot's **HTML section**

---

## Option 3: HubSpot Drag & Drop Module

**Best for:** Creating a reusable custom module

### Steps:
1. Go to **Marketing → Files and Templates → Design Tools**
2. Create a new **Custom Module**
3. Add a **CSS field** and paste contents from `styles.css`
4. Add an **HTML field** and paste contents from `content.html`
5. Don't forget to add the Google Fonts link in your template header

---

## Important Notes

### ✅ Features That Work in HubSpot
- Fully responsive design (mobile, tablet, desktop)
- Sticky header navigation
- Smooth scroll animations
- All hover effects
- All working links (phone, email, contact forms)
- No JavaScript required

### 🔧 Customization
All colors and styles use CSS variables defined at the top of `styles.css`:

```css
:root {
    --primary-blue: #0967b7;
    --primary-green: #78ac19;
    --text-dark: #1a1a1a;
    /* ... etc */
}
```

Change these values to match your brand colors!

### 📱 Mobile Optimization
The page automatically adjusts for:
- Desktop (1024px+)
- Tablet (768px - 1023px)
- Mobile (under 768px)

### ⚡ Performance
- Pure CSS (no external libraries)
- Fast loading
- No jQuery or heavy frameworks
- Optimized animations

---

## Testing Checklist

After pasting into HubSpot, verify:

- [ ] Google Fonts are loading (check header text)
- [ ] Phone number links work on mobile
- [ ] All buttons link to correct URLs
- [ ] Sticky header works when scrolling
- [ ] Mobile responsive design works
- [ ] All animations appear smooth

---

## Support

For issues or customization help:
- **Email:** chris@gmedicareteam.com
- **Phone:** (248) 871-7756

---

## File Structure

```
HDGBundle/
├── index.html              # Complete standalone page
├── styles.css              # CSS only
├── content.html            # HTML content only
└── HUBSPOT_INSTRUCTIONS.md # This file
```

**Last Updated:** 2024
