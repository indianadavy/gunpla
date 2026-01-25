# Gunpla Management System

A Claude Code-native system for managing your Gunpla hobby: paints, kits, tools, consumables, color matching, and mixing recipes.

## Philosophy

- **No application needed**: Claude Code CLI is your interface
- **Data-first approach**: Human-readable JSON/Markdown files
- **Git-friendly**: All data versioned, shareable with the community
- **Minimal code**: Simple utilities only when needed
- **AI-powered**: Leverage Claude's vision for color analysis

## Quick Start

Just talk to Claude naturally about your Gunpla needs:

```
"I just bought Tamiya XF-2 Flat White, add it to my inventory"
"What paints do I have for a dark metallic gray?"
"I want to start building my MG Barbatos"
"Add RG Sazabi to my wishlist"
"Here's a photo of the blue I want to match" (upload image)
"Update my Barbatos build - completed inner frame today"
"What tools do I need for water slide decals?"
"I'm running low on Mr. Color Thinner"
```

## Directory Structure

```
gunpla/
├── README.md                          # This file
├── .gitignore                         # Excluded files
├── paints/
│   ├── inventory.json                 # Your paint collection
│   └── brands/                        # Brand reference data
│       ├── tamiya.json
│       ├── vallejo.json
│       └── mr-color.json
├── consumables/
│   └── inventory.json                 # Thinners, top coats, etc.
├── tools/
│   ├── inventory.json                 # Your tools
│   └── recommendations.json           # Tool recommendations by technique
├── kits/
│   ├── wishlist.json                  # Kits to buy
│   ├── backlog/                       # Owned but not started
│   ├── in-progress/                   # Active builds
│   ├── completed/                     # Finished builds
│   ├── .template-backlog.md           # Template for backlog kits
│   ├── .template-in-progress.md       # Template for active builds
│   └── .template-completed.md         # Template for completed builds
├── recipes/
│   └── {recipe-id}.json               # Paint mixing recipes
├── references/
│   ├── colors/                        # Color reference images
│   └── techniques/                    # Technique guides
└── scripts/                           # Optional utilities
```

## Common Workflows

### Paint Management

**Add paint to inventory:**
```
"Add Tamiya XF-1 Flat Black to inventory, 23ml bottle, bought today"
"I just got Vallejo Mecha Color Dark Gray (69.005)"
```

**Find paints:**
```
"What gray paints do I have?"
"Do I have any metallics in stock?"
"Show me my Tamiya paints"
"What paints work for inner frames?"
```

**Check paint status:**
```
"How much Tamiya White do I have left?"
"What paints am I running low on?"
```

### Color Analysis & Matching

**Analyze a color:**
```
"Here's a photo of the blue I want for Barbatos" (upload image)
Claude will:
- Analyze the dominant colors using vision
- Find closest matches in your inventory
- Suggest mixing recipes if needed
- Save the reference for future use
```

**Create mixing recipe:**
```
"Create a recipe for that Barbatos blue we analyzed"
Claude will:
- Create a recipe with paint ratios
- Link it to the color reference
- Save it for reuse
```

### Kit Management

**Add to wishlist:**
```
"Add RG Sazabi to my wishlist, high priority"
"I want to build MG Barbatos eventually, medium priority"
```

**Move to backlog (when purchased):**
```
"I bought the Sazabi, move it to backlog"
Claude will:
- Remove from wishlist
- Create backlog file with template
- Ask about planned techniques
- Check tool requirements
```

**Start a build:**
```
"I'm ready to start the Sazabi"
"Move Sazabi to in-progress"
Claude will:
- Move to in-progress directory
- Add started date
- Create detailed build plan with phases
- Generate technique-specific checklists
```

**Track progress:**
```
"Update Sazabi - completed inner frame assembly"
"Add to build log: painted the red armor pieces today"
"Mark Phase 2 complete for Barbatos"
```

**Complete a build:**
```
"I finished the Sazabi!"
Claude will:
- Move to completed directory
- Ask for final thoughts
- Request rating and photos
- Archive build log
```

### Build Planning

**Get tool recommendations:**
```
"What do I need for water slide decals?"
"I want to do panel lining, what tools are required?"
"What's needed for weathering?"
Claude will:
- Read tool recommendations
- Check your inventory
- List what you have vs. need
- Suggest alternatives
```

**Plan a build:**
```
"Help me plan my RG Sazabi build with custom painting and decals"
Claude will:
- Check planned techniques
- Verify required tools/consumables
- Create shopping list if needed
- Generate phased build plan
```

### Consumables Management

**Add consumables:**
```
"Add Tamiya X-20A Acrylic Thinner, 250ml bottle"
"I bought Mr. Super Clear Flat spray, 2 cans"
```

**Track usage:**
```
"Update Mr. Color Thinner - about half remaining"
"Mark Vallejo retarder as low"
```

**Find compatible products:**
```
"What thinners work with acrylic paints?"
"What do I use to thin Mr. Color lacquers?"
```

### Tool Tracking

**Add tools:**
```
"Add Godhand SPN-120 nippers, bought for $65"
"I got an Iwata Neo CN airbrush"
```

**Check tool inventory:**
```
"What nippers do I have?"
"Show me my airbrush setup"
```

## Data Files Explained

### Paint Inventory
`paints/inventory.json` - Your personal paint collection

Each paint entry includes:
- Brand, line, name, color code
- Base type (acrylic/lacquer)
- Finish (flat/gloss/satin)
- RGB values (for color matching)
- Quantity remaining
- Purchase date and notes

### Brand References
`paints/brands/*.json` - Reference data for paint brands

Contains:
- Common color codes and RGB values
- Paint line information (X, XF, Mecha Color, etc.)
- Thinning ratios
- Usage notes and safety info

### Consumables
`consumables/inventory.json` - Thinners, retarders, top coats

Tracks:
- Type (thinner/retarder/top-coat)
- Base type (acrylic/lacquer/enamel)
- Compatibility with paint brands
- Quantity/status
- Usage notes

### Tools
`tools/inventory.json` - Your tool collection
`tools/recommendations.json` - What tools are needed for each technique

Tool inventory tracks:
- Tool type (nippers/airbrush/panel-lining)
- Brand and quality level
- Purchase info
- Condition

Recommendations organized by technique:
- Panel lining
- Decals
- Top coating
- Painting
- Weathering
- Scribing

### Kits

**Wishlist** (`kits/wishlist.json`): Kits you want to buy
- Priority level
- Estimated price
- Build goals

**Backlog** (`kits/backlog/*.md`): Owned, not started
- Kit details
- Planned techniques
- Tool/consumable checklist

**In Progress** (`kits/in-progress/*.md`): Active builds
- Detailed build plan with phases
- Build log with dates
- Paint plan table
- Photos and notes

**Completed** (`kits/completed/*.md`): Finished builds
- Final techniques used
- Build highlights and challenges
- Photos and rating
- Lessons learned

### Recipes
`recipes/*.json` - Paint mixing recipes

Each recipe includes:
- Paint IDs and mixing ratios
- Thinner ratio and airbrush settings
- Link to color reference
- Test results
- Which kits it was used in

### Color References
`references/colors/{id}/` - Color analysis and matching

Each reference contains:
- Original photo
- RGB analysis by Claude
- Closest stock paint matches
- Recommended mixing recipe

## Tips for Using the System

### Ask Claude Naturally
Don't worry about exact syntax. Claude understands natural language:
- "Add paint" or "I bought a new paint" both work
- "Start building" or "Begin work on" are equivalent
- "What do I need" or "Check requirements" both understood

### Let Claude Help You Plan
Before starting a build:
```
"I want to build RG Sazabi with panel lining, decals, and matte top coat - what do I need?"
```
Claude will check your inventories and create a complete plan.

### Use Color Analysis
Take photos of:
- Anime/artwork colors you want to match
- Other finished builds you like
- Physical paint samples
- Box art details

Claude can analyze and find matches or create recipes.

### Track Your Progress
Regular updates help you remember what you did:
```
"Update Barbatos log - assembled torso, arms need more sanding"
```

### Commit Your Changes
After major updates, ask Claude to commit:
```
"Commit these changes to git"
```

This creates a history of your hobby progress.

### Share Recipes
Your recipes are shareable. If you create a great color match:
```
"Show me the recipe for Barbatos blue"
```
Then share the JSON with the community!

## Safety Reminders

Claude will remind you about safety when needed:

- **Lacquer paints** (Mr. Color): Require ventilation and respirator
- **Panel line accent**: Enamel-based, use with care on bare plastic
- **Spray cans**: Use outdoors or in spray booth
- **Sharp tools**: Nippers and knives require careful handling

## Git Workflow

All data is git-friendly:

```bash
# Claude can commit for you
"Commit my paint inventory updates"

# Or you can commit manually
git add paints/inventory.json
git commit -m "Added new Tamiya paints"

# Push to share with others or backup
git push
```

## Customization

Feel free to:
- Add custom fields to JSON files
- Create additional reference files
- Add your own technique guides in `references/techniques/`
- Modify templates to match your workflow

Claude will adapt to your modifications.

## Example Session

```
You: "I just bought Tamiya XF-2 Flat White and XF-1 Flat Black, add them to inventory"
Claude: [Updates paints/inventory.json with both paints]

You: "Add RG Nu Gundam to my wishlist"
Claude: [Updates kits/wishlist.json]

You: "Actually I just bought it, move to backlog"
Claude: [Creates kits/backlog/rg-nu-gundam.md with template]

You: "I want to do panel lining and matte top coat, what do I need?"
Claude: [Checks tool recommendations, compares with your inventory, provides list]

You: "Start the Nu Gundam build"
Claude: [Moves to in-progress/, creates detailed build plan]

You: "Update Nu Gundam - finished building the inner frame"
Claude: [Adds entry to build log with today's date]

You: "Here's a photo of the blue I want for my custom color scheme"
Claude: [Analyzes photo, finds closest paints, suggests mixing recipe]

You: "Create that recipe and link it to Nu Gundam"
Claude: [Creates recipe JSON, updates kit's paint plan]

You: "Commit all changes"
Claude: [Commits to git with descriptive message]
```

## Questions?

Just ask Claude:
```
"How do I [task]?"
"What's the best way to [goal]?"
"Explain [concept]"
```

Claude understands Gunpla terminology and can provide expert guidance throughout your build process.

## Community Sharing

Consider sharing:
- Your paint recipes (in `recipes/`)
- Technique guides (in `references/techniques/`)
- Tool recommendations
- Build experiences

Just push your repo to GitHub and help other Gunpla builders!

---

**Happy Building!**

This system grows with you. Start simple (tracking kits and paints), then expand as you develop your skills and techniques.
