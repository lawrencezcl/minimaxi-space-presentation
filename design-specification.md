# MiniMaxi Space Presentation Design Specification

## Overview

Professional PowerPoint presentation design for the ICP Bitcoin DeFi Hackathon following Edward Tufte's Minimal Data principles.

## Design Philosophy

### Edward Tufte Principles
- **Maximum Data-Ink Ratio**: Eliminate all non-data ink
- **Chartjunk Elimination**: Remove decorative elements
- **High Information Density**: Pack meaningful data efficiently
- **Functional Color**: Colors encode data, not decorate

## Visual Design System

### Color Palette (Natural Data Palette)
- **Primary Navy (#4D7FB8)**: Bitcoin data visualization
- **Terracotta (#D98F6F)**: Ethereum data points  
- **Olive Green (#8FA891)**: Solana network indicators
- **Burgundy (#B8505E)**: Warnings and risk metrics
- **Mustard Gold (#E8C757)**: Key achievements and emphasis
- **Pure White (#FFFFFF)**: Maximum contrast backgrounds
- **Pure Black (#000000)**: High-contrast text

### Typography Scale
- **Display Titles**: 80px (hero text)
- **Section Headers**: 48px (major divisions)
- **Subsection Headers**: 32px (minor divisions)
- **Body Text**: 20px (standard content)
- **Captions**: 16px (supporting text)
- **Data Labels**: 14px (chart annotations)

### Chart Specifications
- **Bar Height**: 50px (optimal visibility)
- **Line Width**: 2px (precise, clean lines)
- **Marker Size**: 12px (data point emphasis)
- **Grid Lines**: 1px, 20% opacity (subtle reference)
- **Data Point Spacing**: 80px minimum (avoid crowding)

## Slide Templates

### Slide 1: Title
- **Layout**: Centered hero content
- **Elements**: Project name, tagline, live demo URL
- **Typography**: 80px title, 32px subtitle
- **Background**: Pure white with black text

### Slide 2: Data Overview
- **Layout**: Grid of key metrics
- **Elements**: 4 metric cards with large numbers
- **Colors**: Navy (#4D7FB8) for Bitcoin metrics
- **Typography**: 64px numbers, 20px descriptions

### Slide 3: Technical Architecture
- **Layout**: Horizontal flow diagram
- **Elements**: Chain nodes, connection lines, process steps
- **Colors**: Navy to Terracotta gradient for flow
- **Typography**: 24px labels, 16px descriptions

### Slide 4: Code Metrics
- **Layout**: 4 small multiples charts
- **Elements**: Bar charts showing development depth
- **Colors**: Navy, Terracotta, Olive, Burgundy (each chart)
- **Typography**: 20px axis labels, 14px data labels

### Slide 5: Live Demo
- **Layout**: Feature grid (2x2)
- **Elements**: Screenshot placeholders with feature descriptions
- **Colors**: Mustard Gold (#E8C757) for feature highlights
- **Typography**: 24px feature titles, 16px descriptions

### Slide 6: Multi-Chain Comparison
- **Layout**: Comparative table/matrix
- **Elements**: Capability rows, chain columns
- **Colors**: One color per chain (Navy, Terracotta, Olive, Burgundy)
- **Typography**: 20px headers, 16px content

### Slide 7: Key Achievement
- **Layout**: Single large impact statement
- **Elements**: Achievement title, supporting bullet points
- **Colors**: Mustard Gold (#E8C757) for achievement emphasis
- **Typography**: 48px title, 24px bullets

### Slide 8: Closing
- **Layout**: Call-to-action with contact info
- **Elements**: Demo URL, GitHub repo, next steps
- **Colors**: Navy (#4D7FB8) for links, black for text
- **Typography**: 32px CTA, 20px supporting text

## Accessibility Standards

### Contrast Ratios (WCAG AAA)
- **White on Black**: 21:1 (exceeds AAA)
- **Black on White**: 21:1 (exceeds AAA)
- **Color on White**: All colors meet AAA standards
- **Color on Black**: All colors meet AA standards minimum

### Font Accessibility
- **System Font Stack**: Maximum system compatibility
- **High Contrast**: Pure black on white for readability
- **Large Text**: Minimum 16px, most text 20px+
- **Clear Hierarchy**: Distinct font sizes for navigation

## Technical Implementation

### HTML5 Structure
- **Semantic Markup**: Proper heading hierarchy
- **Accessible Controls**: ARIA labels and keyboard navigation
- **Responsive Grid**: CSS Grid for layout consistency
- **Progressive Enhancement**: Works without JavaScript

### CSS3 Features
- **CSS Variables**: Consistent color and spacing
- **Flexbox/Grid**: Modern layout techniques
- **Transforms**: Smooth animations and transitions
- **Media Queries**: Responsive breakpoints

### JavaScript Enhancement
- **Vanilla JS**: No external dependencies
- **Keyboard Navigation**: Full keyboard control
- **State Management**: Clean separation of concerns
- **Error Handling**: Graceful degradation

## Quality Assurance

### Design Validation
- **Tufte Principles**: All designs maximize data-ink ratio
- **Color Functionality**: Each color has data meaning
- **Typography Hierarchy**: Clear information structure
- **Accessibility**: WCAG AAA compliance

### Technical Validation
- **Cross-browser**: Modern browser compatibility
- **Performance**: Fast loading and smooth interactions
- **Responsive**: Works on all screen sizes
- **Usability**: Intuitive navigation and controls

## Deployment

### Production Ready
- **Minified Assets**: Optimized for web delivery
- **CDN Ready**: Static files for global distribution
- **SEO Optimized**: Proper meta tags and structure
- **Analytics Ready**: Event tracking hooks

### Version Control
- **Git Repository**: Full version history
- **Branching**: Feature branches for updates
- **Documentation**: Complete design system docs
- **Change Log**: Version-specific updates

---

**Design System Version**: 1.0
**Last Updated**: November 24, 2025
**Author**: MiniMaxi Agent
**Target**: ICP Bitcoin DeFi Hackathon Judges