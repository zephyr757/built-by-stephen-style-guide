# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a brand design system repository for "Built by Stephen" - a design studio with a distinctive aesthetic centered around glassmorphism and tactile visual elements.

## Key Brand Elements

**Color System:**
- Primary signature color: Jadeite (#3BC3A6) - always present across all modes
- Two color modes: "Vaporwave" (light) and "Synthwave" (dark)
- CSS variable prefix: `--bbs-` for all design tokens

**Typography:**
- Primary font: Poppins (weights: 200 Thin, 400 Regular, 600 Semi-Bold)
- Fallback: system-ui, sans-serif

**Visual Language:**
- Core principle: Everything should feel like "solid glass objects stacked with light distortion"
- 8pt grid spacing system (2, 4, 8, 12, 16, 24, 32, 48, 64)
- Soft radii values (6, 10, 14, 20, 28, 36)
- Glassmorphism + skeuomorphic textures
- Icons: Lucide icon set

**Voice & Tone:**
- Friendly, down-to-earth, Gen-Z meets millennial
- Should sound like "a bestie explaining something"
- Avoid corporate language

## File Structure

- `bbs-style-guide.md` (v2025-09) - Source-of-truth design system documentation
- `builtbystephen.css` - Logo component styles
- SVG assets for logos and brand elements
- Legacy guides/zips are archived (do not update; remove as needed)

## Logo Implementation

The logo uses a heart symbol (♡) in Jadeite color as a signature element:
- Horizontal layout: inline-flex with gap
- Vertical layout: stacked with centered alignment
- Heart always uses Jadeite (#3bc3a6)

## Development Notes

This appears to be a static design system repository focused on brand assets rather than a development project with build tools. When working with this codebase:

1. Maintain the glassmorphism aesthetic principles
2. Use the established color tokens and spacing system
3. Follow the voice and tone guidelines in any copy
4. Preserve the tactile, "glowing glass" visual metaphor
5. Ensure WCAG 2.2 AA accessibility compliance (except for decorative elements)
