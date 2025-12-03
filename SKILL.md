# Aozora Studio Brand Guidelines Skill

## Overview

This skill provides comprehensive brand guidelines for Aozora Studio, ensuring consistent design and communication across all digital products. When Claude Code generates UI components, layouts, or content, it should reference these guidelines to maintain brand integrity.

## When to Use This Skill

Use this skill when:
- Generating UI components (buttons, forms, cards, etc.)
- Creating page layouts or dashboards
- Writing user-facing copy or documentation
- Selecting colors, typography, or spacing
- Building React/Next.js components
- Styling with CSS or Tailwind CSS
- Designing landing pages or management screens

## Brand Concept

Aozora Studio embodies **"transparency like the blue sky, with unwavering reliability"**. The brand prioritizes:

- **User reassurance**: Creating a sense of security and trust
- **Calm sincerity**: Conveying honesty and authenticity
- **Minimal functionality**: Removing excessive decoration for clarity
- **Functional design**: Ensuring intuitive, seamless user experiences

## Core Values

1. **Integrity (誠実性)**: Provide information accurately and honestly
2. **Transparency (透明性)**: Maintain clear and consistent UI
3. **Functionality (機能性)**: Design intuitive, frictionless interactions
4. **Quiet Futurism (静かな未来感)**: Embrace modern design without flashiness

## Color Palette

### Primary Colors

**Aozora Blue**
- HEX: `#1A73E8`
- Usage: Buttons, links, primary action elements
- Tailwind equivalent: `bg-[#1A73E8]` or create custom color

**Deep Sky Blue**
- HEX: `#0F5EC5`
- Usage: Hover states, active states, accents
- Tailwind equivalent: `bg-[#0F5EC5]`

**Light Air Blue**
- HEX: `#E8F2FF`
- Usage: Background sections, card backgrounds
- Tailwind equivalent: `bg-[#E8F2FF]`

### Secondary Colors

**White**
- HEX: `#FFFFFF`
- Usage: Base background color
- Tailwind: `bg-white`

**Cool Gray**
- HEX: `#F4F6F8`
- Usage: Supporting backgrounds
- Tailwind: `bg-[#F4F6F8]`

**Steel Gray**
- HEX: `#6B7A8F`
- Usage: Explanatory text, supplementary information
- Tailwind: `text-[#6B7A8F]`

### Color Usage Rules

✅ **DO:**
- Build UI using only blue, white, and gray systems
- Use gradients only from Aozora Blue → Light Air Blue
- Maintain WCAG AA contrast ratio minimum
- Use Aozora Blue for all primary actions

❌ **DON'T:**
- Use strong red, yellow, or purple
- Apply gradients outside the approved range
- Use low-contrast color combinations

## Typography

### Font Families

**Japanese Text:**
```css
font-family: 'Noto Sans JP', sans-serif;
```
- Weights: Regular (400), Medium (500), Bold (700)

**English Text:**
```css
font-family: 'Inter', sans-serif;
```
- Weights: Regular (400), Medium (500), Bold (700)

### Font Sizes (Hierarchical System)

| Element | Size | Usage |
|---------|------|-------|
| H1 | 28px | Page titles |
| H2 | 22px | Section headings |
| Body | 16px | Main content |
| Caption | 14px | Supplementary text |

### Typography Rules

- **Line height**: 1.6 for all body text
- **Text style**: Concise, polite, minimal decoration
- **Sentence length**: Aim for under 50 characters per sentence
- **Structure**: Use bullet points to organize information
- **Voice**: Avoid overly casual tone; maintain professional clarity

## Component Guidelines

### Buttons

**Primary Button**
```css
background-color: #1A73E8;
border-radius: 12px;
height: 40px-48px;
padding: 12px 24px;
box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05); /* minimal */
```

**States:**
- Default: `#1A73E8`
- Hover: `#0F5EC5`
- Disabled: `#F4F6F8` with `#6B7A8F` text

**Tailwind Example:**
```jsx
<button className="bg-[#1A73E8] hover:bg-[#0F5EC5] disabled:bg-[#F4F6F8] 
  text-white rounded-xl h-12 px-6 shadow-sm transition-colors">
  Button Text
</button>
```

### Cards

**Card Styling**
```css
background-color: #FFFFFF or #E8F2FF;
border-radius: 16px;
box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05); /* subtle only */
padding: 24px-32px;
```

**Tailwind Example:**
```jsx
<div className="bg-white rounded-2xl shadow-sm p-8">
  {/* Card content */}
</div>
```

### Forms

**Input Fields**
```css
border: 1px solid #F4F6F8;
border-radius: 8px;
padding: 12px 16px;
font-size: 16px;
```

**States:**
- Focus: `border-color: #1A73E8` with subtle outline
- Placeholder: `color: #6B7A8F`
- Label: minimum 14px

**Tailwind Example:**
```jsx
<input 
  className="border border-[#F4F6F8] rounded-lg px-4 py-3 w-full
    focus:border-[#1A73E8] focus:outline-none focus:ring-2 focus:ring-[#1A73E8]/20
    placeholder:text-[#6B7A8F]"
  placeholder="Enter text..."
/>
```

## Layout & Spacing

### Spacing System

| Context | Spacing |
|---------|---------|
| Between sections | 48px-72px |
| Between components | 16px-24px |
| Card internal padding | 24px-32px |

**Tailwind Spacing:**
- Section gaps: `space-y-12` or `space-y-16`
- Component gaps: `space-y-4` or `space-y-6`
- Card padding: `p-6` or `p-8`

### Layout Principles

1. **Breathing room**: Don't overcrowd a single screen
2. **Hierarchy**: Use spacing to create clear visual hierarchy
3. **Consistency**: Maintain consistent spacing throughout
4. **Whitespace**: Embrace generous whitespace for clarity

**Example Layout Structure:**
```jsx
<div className="max-w-6xl mx-auto space-y-16 py-12">
  <section className="space-y-6">
    <h1 className="text-[28px] font-bold">Section Title</h1>
    <div className="grid grid-cols-3 gap-6">
      {/* Cards with consistent spacing */}
    </div>
  </section>
</div>
```

## Tone & Manner

### Writing Guidelines

✅ **DO:**
- Use polite, calm language
- Organize information with bullet points
- Keep sentences under 50 characters
- Use clear, definitive predicates
- Minimize decorative language

❌ **DON'T:**
- Use overly casual tone
- Write long, complex sentences
- Include unnecessary adjectives
- Use ambiguous expressions

### Example Comparisons

**Poor:**
```
当社のすごく便利で画期的な新しいサービスを是非ご利用ください!
```

**Good:**
```
新サービスをご利用いただけます。
シンプルな操作で、必要な情報にすぐアクセスできます。
```

## Prohibited Elements

❌ **Never use:**
- Bright, highly saturated colors
- Border radius exceeding 24px (avoid "too round" UI)
- Heavy drop shadows
- Meaningless decoration or 3D effects
- Verbose explanatory text
- Excessive animations

## Code Implementation Examples

### React Component with Brand Styles

```jsx
import React from 'react';

export const AozoraButton = ({ children, variant = 'primary', ...props }) => {
  const baseClasses = "rounded-xl h-12 px-6 font-medium transition-colors shadow-sm";
  
  const variants = {
    primary: "bg-[#1A73E8] hover:bg-[#0F5EC5] text-white",
    secondary: "bg-[#E8F2FF] hover:bg-[#1A73E8]/10 text-[#1A73E8]",
  };
  
  return (
    <button 
      className={`${baseClasses} ${variants[variant]}`}
      {...props}
    >
      {children}
    </button>
  );
};

export const AozoraCard = ({ children, className = "" }) => {
  return (
    <div className={`bg-white rounded-2xl shadow-sm p-8 ${className}`}>
      {children}
    </div>
  );
};
```

### Tailwind Configuration

Add to `tailwind.config.js`:

```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        'aozora-blue': '#1A73E8',
        'deep-sky-blue': '#0F5EC5',
        'light-air-blue': '#E8F2FF',
        'cool-gray': '#F4F6F8',
        'steel-gray': '#6B7A8F',
      },
      fontFamily: {
        'sans': ['Inter', 'Noto Sans JP', 'sans-serif'],
      },
      borderRadius: {
        'aozora': '12px',
        'aozora-card': '16px',
      },
    },
  },
};
```

### CSS Custom Properties

```css
:root {
  /* Colors */
  --aozora-blue: #1A73E8;
  --deep-sky-blue: #0F5EC5;
  --light-air-blue: #E8F2FF;
  --cool-gray: #F4F6F8;
  --steel-gray: #6B7A8F;
  
  /* Typography */
  --font-size-h1: 28px;
  --font-size-h2: 22px;
  --font-size-body: 16px;
  --font-size-caption: 14px;
  --line-height: 1.6;
  
  /* Spacing */
  --spacing-section: 48px;
  --spacing-component: 16px;
  --spacing-card: 24px;
  
  /* Border Radius */
  --radius-button: 12px;
  --radius-card: 16px;
  --radius-input: 8px;
}
```

## Usage Scenarios

### 1. Dashboard Generation

When creating a dashboard:
- Use white or Light Air Blue backgrounds
- Organize with generous spacing (48-72px between sections)
- Use Aozora Blue for primary actions
- Apply consistent card styling with 16px border radius
- Keep shadows minimal (0-1px)

### 2. Landing Page

When building a landing page:
- Start with clear H1 (28px) headlines
- Use Aozora Blue for CTAs
- Maintain breathing room between sections
- Apply gradient backgrounds (Aozora Blue → Light Air Blue) sparingly
- Keep copy concise and clear

### 3. Form Design

When creating forms:
- Use 14px+ labels in Steel Gray
- Apply Aozora Blue focus states
- Maintain consistent 8px input border radius
- Provide clear validation feedback
- Keep form fields vertically spaced with 16-24px gaps

## Quality Checklist

Before finalizing any design or component, verify:

- [ ] Colors are limited to approved palette (blue, white, gray)
- [ ] Border radius doesn't exceed 24px
- [ ] Shadows are subtle (0-1px max)
- [ ] Typography follows size hierarchy
- [ ] Line height is 1.6 for body text
- [ ] Spacing is consistent and generous
- [ ] Contrast meets WCAG AA standards
- [ ] Copy is concise and polite
- [ ] No unnecessary decorations
- [ ] Buttons use approved heights (40-48px)

## Designer-Developer Communication

This brand guideline serves as:
- Common language between designers and engineers
- Reference for CSS/Tailwind/React style generation
- Basis for component library development
- Quality assurance checklist
- Consistency maintenance tool

## Version & Updates

**Current Version**: 1.0
**Last Updated**: 2025

When brand guidelines are updated, ensure:
1. All components are reviewed for compliance
2. Existing implementations are audited
3. Team members are notified of changes
4. Documentation is updated across all platforms

---

## Quick Reference

**Primary Action Color**: `#1A73E8`  
**Hover State**: `#0F5EC5`  
**Background Accent**: `#E8F2FF`  
**Text Color**: Default black, captions `#6B7A8F`  
**Border Radius**: 12px buttons, 16px cards  
**Spacing**: 16-24px components, 48-72px sections  
**Font**: Noto Sans JP / Inter  
**Line Height**: 1.6  

---

This skill should be referenced whenever Claude Code generates UI components, layouts, or content for Aozora Studio products.
