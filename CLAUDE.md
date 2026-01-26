# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## System Overview

This is a **Gunpla Management System** - a data-driven inventory and tracking system for Gunpla (Gundam plastic models) hobby. There is no application to run. The system consists of JSON and Markdown files that track paints, kits, consumables, tools, recipes, and build progress.

**Key Philosophy:**
- Claude Code CLI is the interface - users interact via natural language
- All data is human-readable JSON/Markdown files
- Git-friendly for version control and community sharing
- AI-powered color analysis using Claude's vision capabilities

## Data Structure

### Core Data Files

**paints/inventory.json**
- User's complete paint collection (85+ paints across multiple brands)
- Schema: `{paints: [{id, brand, line, name, code, base_type, finish, rgb, quantity_ml, container_size_ml, purchase_date, status, notes}]}`
- Status values: "in-stock", "low"
- Base types: "acrylic", "lacquer"
- Paint lines: Tamiya (X, XF), Vallejo (Model Color, Model Air, Panzer Aces), Mr. Color, Ray Studio

**paints/brands/*.json**
- Reference data for paint brands (Tamiya, Vallejo, Mr. Color)
- Contains standard color codes, RGB values, thinning ratios, safety notes
- Used for looking up paint metadata when adding to inventory

**consumables/inventory.json**
- Thinners, retarders, primers, panel line accent, weathering products, decal solutions, Gundam markers
- Schema varies by category but includes: `{id, name, category, type, brand, quantity_*, status, compatible_with, notes}`
- Categories: "thinner", "retarder", "primer", "panel-lining", "weathering", "decal-solution", "additive", "adhesive", "oil-paint", "detail-painting"

**tools/inventory.json**
- Physical tools owned by user (nippers, airbrush, scribers, pin vise, etc.)
- Schema: `{id, name, category, brand, quality, purchase_date, price, status, condition, notes}`

**tools/recommendations.json**
- Tool requirements organized by technique (panel-lining, decals, top-coat, painting, weathering, scribing)
- Each technique has "required" and "recommended" tool lists with alternatives

**kits/wishlist.json**
- Kits user wants to buy
- Schema: `{wishlist: [{id, name, grade, scale, manufacturer, priority, estimated_price, notes, added_date}]}`

**kits/{backlog,in-progress,completed}/*.md**
- Individual kit tracking files (Markdown format)
- Lifecycle: wishlist → backlog → in-progress → completed
- In-progress files have detailed build plans with phases, checklists, paint plans, build logs

**recipes/{recipe-id}.json**
- Paint mixing recipes for custom colors
- Links to color references, includes paint ratios, thinning info, test results, used-in-kits list

## Common Operations

### Adding Items to Inventory

When user says "I bought [paint/tool/consumable]":
1. Read the appropriate inventory JSON file
2. Add new entry with proper schema structure
3. Use brand reference files (paints/brands/*.json) to populate metadata
4. Ask user for missing details (purchase date, quantity, etc.)
5. Update `last_updated` field to current date
6. Commit changes with descriptive message

### Updating Kit Status

**Wishlist → Backlog:**
- Remove from `kits/wishlist.json`
- Create `kits/backlog/{kit-id}.md` using `.template-backlog.md`
- Ask about planned techniques and populate checklist

**Backlog → In-Progress:**
- Move file from `backlog/` to `in-progress/`
- Use `.template-in-progress.md` structure
- Add "Started" date
- Generate phased build plan based on planned techniques

**In-Progress → Completed:**
- Move file from `in-progress/` to `completed/`
- Use `.template-completed.md` structure
- Ask for completion date, ratings, final photos

### Build Log Updates

When user reports progress on active build:
1. Read `kits/in-progress/{kit-id}.md`
2. Add timestamped entry to "Build Log" section
3. Update relevant checklist items
4. Optionally update phase status

### Color Analysis (Vision Capability)

When user uploads color reference photo:
1. Create `references/colors/{reference-id}/` directory
2. Save photo as `photo.jpg`
3. Analyze dominant RGB values using vision
4. Read paint inventory to find closest matches
5. Create `metadata.json` with analysis results
6. Optionally create mixing recipe if user approves

## Natural Language Interaction Patterns

Users interact conversationally. Common patterns:

**Inventory Management:**
- "Add [item] to inventory"
- "I just bought [item]"
- "What [color/type] [paints/tools] do I have?"
- "Update [item] - [status change]"

**Kit Tracking:**
- "Add [kit] to wishlist"
- "Move [kit] to backlog/in-progress"
- "Update [kit] - [progress notes]"
- "I finished [kit]"

**Build Planning:**
- "What tools do I need for [technique]?"
- "Help me plan [kit] build with [techniques]"
- "Check what I'm missing for [technique]"

**Color Matching:**
- "Here's a photo of [color] I want to match" (with image upload)
- "What paints work for [description]?"
- "Create a recipe for [color]"

## Git Workflow

After updates, commit with Co-Authored-By tag:
```bash
git add [files]
git commit -m "[descriptive message]

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
git push
```

Use descriptive commit messages that summarize changes (e.g., "Add 13 Tamiya paints to inventory", "Move HG Gouf Custom to in-progress").

## Important Notes

- **Always read before write**: Read inventory files before updating to understand current state
- **Preserve duplicates**: Some items have duplicates (e.g., multiple bottles of same paint) - track separately with unique IDs
- **Date format**: Use YYYY-MM-DD for all dates
- **Low stock warnings**: Alert user when paints/consumables marked as "low" status
- **Safety reminders**: Warn about lacquer paint ventilation requirements and proper PPE
- **Template usage**: Use `.template-*.md` files as basis for new kit tracking files
- **Weathering products**: Stored in consumables, not paints (Model Wash, Weathering Effects, oil paints for weathering)
- **Brand compatibility**: Track which thinners/primers work with which paint brands in `compatible_with` field

## Current Inventory Summary

As of last update:
- **85 paints** (22 Tamiya, 4 Mr. Color/Hobby, 47 Vallejo, 12 Ray Studio)
- **54 consumables** (primers, thinners, weathering products, markers, decal solutions)
- **2 tools** (pin vise, scriber - in active use on RX-78-2 build)
- **4 kits in wishlist**
- **3 kits in-progress** (RX-78-2 EG, HG Leo, HG Gouf Custom)
- **2 kits completed** (RG Strike, HG Burning Gundam)

User is actively working on scribing panel lines for RX-78-2 Entry Grade with full weapon set.
