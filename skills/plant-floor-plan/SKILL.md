---
name: plant-floor-plan
description: Turns a plant's floor plan or layout drawing into clean CAD with Aginera — a DXF/DWG of the layout and measured areas per cell, zone or bay, for layout changes, cost allocation and expansion planning. Gives Claude for Manufacturing's daily-production-report a cleanly labelled layout to draw its floor view from. Use when someone says "set up our floor plan," "the floor view can't read our layout," "convert our plant layout to CAD," or "how many square feet is each cell."
---

# Plant floor plan → CAD and measurements

Read `../../shared/aginera-basics.md` first.

## What the user can get

| Want | Aginera tools | Cost |
|---|---|---|
| A clean CAD layout (DXF/DWG) | `convert_pdf_to_cad`, `get_cad_file` | Check and view free; download paid on free accounts |
| Areas per cell, zone or bay | `run_takeoff` → `get_takeoff_items` | Credits |

Ask which of these the user wants. Run only those.

## Steps

1. **Get the layout in** — *Getting the drawing in*. One project per site,
   named for the site. Note which floor the drawing shows; one floor per
   document.

2. **For the production report's floor view.** Claude for Manufacturing's
   `daily-production-report` reads the plan from a PDF or image, and stops
   when labels are too small or rotated to read. When that happens, or before
   it does:
   - Run the free `convert_pdf_to_cad` check and view the result with
     `get_cad_file`.
   - The CAD's text entities give each machine label verbatim, with its
     position. Use them to prepare the label list (label, area/zone, rough
     position), marking any label the conversion did not produce as unread.
   - Then load `daily-production-report`'s floor-schematic reference and run
     its setup turn with the original plan plus this label list. Its rules
     still govern: the user confirms every machine match before anything is
     saved, and unread labels are asked about, never guessed.

3. **Areas** — on request and after a yes, run a takeoff and report area per
   zone, cell or bay with its sheet. Useful for cost allocation, layout
   changes and expansion budgets.

## Output

The pieces requested: the CAD file, the label list handed to the floor-view
setup, and/or the area table with sheets — each with what
it can and cannot be used for.
