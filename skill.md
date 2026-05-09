---
name: auto-scaling-slide-architecture
description: Architecture rules and constraints for generating responsive, auto-scaling slide layouts that perfectly fit any display (from 4K smartboards to mobile) using a canonical canvas and binary search text maximization.
---

# Auto-Scaling Slide Architecture Skill

## 🎯 Core Objective
Generate responsive presentation slides using a fixed "canonical canvas" and dynamic text scaling. Do not attempt to manage responsiveness through traditional CSS font-size media queries. 

## 🏗️ Core Architecture
1. **Canonical Canvas**: All desktop/large-screen layouts must assume a fixed `1920×1080` canvas.
2. **Viewport Scaling**: Responsiveness is handled entirely by a JavaScript scaler that applies CSS `transform: scale()` to the canonical canvas to fit the actual viewport. (e.g., upscales 2× on 4K, downscales 0.67× on 720p). 
3. **Text Maximization**: Font sizes are calculated at runtime using a JS binary search within the fixed canvas. It finds the largest possible font size that doesn't cause `scrollHeight > clientHeight` overflow within a specific container.
4. **Mobile Fallback**: On mobile, a CSS media query and JS flag remove the `transform: scale()` and switch the layout to a standard flowing, stacked design (`flex-direction: column`). Text maximization still runs, but against the flowing containers.

## 📝 Strict HTML Schema Rules
When generating HTML for these slides, you **must** use the following data attributes to control the scaler:

* `data-group="<name>"`: Applied to a container. Siblings within this group will share the same calculated font size.
* `data-text`: Applied to every individual text element that should scale.
* `data-min="<px>"`: The minimum font size bound for the binary search.
* `data-max="<px>"`: The maximum font size bound (Visual Hierarchy Guardrail). Ensure headlines have higher max limits (e.g., `120`) than body text (`72`) or secondary text (`40`) so sparse text doesn't balloon to absurd sizes.
* `data-no-scale`: Applied to wrappers containing images, tables, footers, or decorative elements so they are ignored by the text fitting engine.

### Example HTML Schema
```html
<div class="slide-canvas">
  <div class="content-wrapper" data-group="headline">
    <h1 data-text data-min="40" data-max="120">Dynamic Headline</h1>
  </div>
  
  <div class="content-wrapper" data-group="body">
    <p data-text data-min="16" data-max="72">This text will scale together...</p>
    <p data-text data-min="16" data-max="72">...with this text to avoid mismatched sizing.</p>
  </div>

  <!-- Non-scaling elements -->
  <div data-no-scale class="image-wrapper">
    <img src="chart.png" alt="Data" />
  </div>
</div>
```

## 🚫 Absolute Constraints (NEVER DO THESE)
As an LLM agent, you must strictly adhere to these limitations. The scaler script owns sizing.
1. **NEVER** set inline `font-size` on scaling elements.
2. **NEVER** set inline `width`, `height`, or `position`.
3. **NEVER** use `overflow: auto` or create scrollable containers. Adding scrollbars breaks the `scrollHeight > clientHeight` checks required by the binary search scaler.
4. **NEVER** attempt to fix perceived layout overflows with CSS. Let the JS binary search resolve text fitting.

## 📱 Mobile CSS Guidelines
When generating the CSS for mobile views:
1. Target mobile via media query.
2. Remove the scale transform: `transform: none !important;`
3. Switch to a flowing layout:
   ```css
   @media (max-width: 768px) {
     .slide-canvas {
       transform: none !important;
       display: flex;
       flex-direction: column;
       height: auto;
       overflow: visible;
       /* Add mobile-specific spacing here */
     }
   }
   ```
