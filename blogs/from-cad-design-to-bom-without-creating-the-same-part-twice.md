---
title: From CAD Design to BOM Without Creating the Same Part Twice
slug: from-cad-design-to-bom-without-creating-the-same-part-twice
date: '2026-12-28T12:00:27.940Z'
updatedAt: '2026-12-28T12:00:27.940Z'
updatedBy: athi Vex
updatedByPhoto: >-
  https://lh3.googleusercontent.com/a/ACg8ocIMeEw0dphZ6QUr3wUhYtuZSSeWWo3IcZ5Z_tW_OIxhuZAhqQ=s96-c
description: >-
  A design arrives from CAD with a bolt the company has stocked for years. Under
  a new name, it gets a new part number. Now there are two records, two purchase
  li
tags:
  - plm
  - bom
  - cadtobom
  - stepfiles
  - partreuse
  - duplicateparts
  - engineeringbom
  - productdevelopment
  - manufacturing
  - prodatiq
  - bommaestro
  - athivex
cover: >-
  https://raw.githubusercontent.com/athivex-2026/blog-files/main/assets/images/1798459205683-cad_design_to_bom_process.png
canonical: >-
  https://athivex.com//blog/from-cad-design-to-bom-without-creating-the-same-part-twice
seoTitle: From CAD Design to BOM Without Creating the Same Part Twice
seoDescription: >-
  A design arrives from CAD with a bolt the company has stocked for years. Under
  a new name, it gets a new part number. Now there are two records, two purchase
  li
seoKeywords:
  - parts
  - part
  - design
  - engineer
  - existing
  - prodatiq
  - step
  - assembly
  - process
  - check
status: published
---

![1798459205683 cad design to bom process](https://raw.githubusercontent.com/athivex-2026/blog-files/main/assets/images/1798459205683-cad_design_to_bom_process.png)

# From CAD Design to BOM Without Creating the Same Part Twice

A design arrives from CAD with a bolt the company has stocked for years. Under a new name, it gets a new part number. Now there are two records, two purchase lines and two stock bins for one bolt. Here is how we put the check before the number is created.

## Why duplicate parts happen in PLM

A CAD assembly records geometry and whatever names the designer typed. It does not know what your company already buys or makes. The same washer can be called *Washer M6* in one project and *Solid1* in the next. If the import trusts names alone, the PLM system grows a second copy.

## The CAD to BOM process

![Nine-step process from CAD design to BOM with a duplicate part check](cad-to-bom-process.png)

1. **CAD design:** export STEP (AP242 carries PMI)
2. **BOMMaestro:** classify and structure (engineer decides)
3. **Send to ProDatiq PLM:** assembly file with shape data
4. **Duplicate check:** number, standard, shape, name, with the Neri catalogue supplying standard parts
5. **Decide each match:** use existing, or new with a reason (engineer decides)
6. **Design items and Design BOM:** only what is new is created
7. **Review and release:** approval in ProDatiq (engineer decides)
8. **Parts and engineering BOM:** existing part numbers reused
9. **Reuse report:** new parts avoided

## What happens at each stage

### Classify the STEP assembly while the design is fresh

BOMMaestro reads the STEP assembly and shows the structure beside the 3D model. The engineer marks standard and made parts, records material, and reads the PMI where the file carries it.

### Check for existing parts before creating new ones

ProDatiq PLM compares each component with what it already holds: part number, standard and size, shape, and name. A shape match can find a part that has been renamed, moved or turned. The Neri catalogue supplies standard parts to compare against.

### Let an engineer decide

The software proposes and the engineer chooses. Use the existing item, or create a new one and say why. A mirrored part measures the same as the original, and a small change in a fillet may barely register, so shape alone is never accepted automatically.

### Release, then build the engineering BOM

Only what is new is created. After review and release, parts and the engineering BOM follow, carrying the existing part numbers where they apply.

## Where the limits are

- A shape match needs shape data on the existing record. Records created without it are matched by number, standard and name.
- Name and standard matching can miss unusual wording.
- The result depends on the quality of the STEP export and of the catalogue behind it.

## Measure part reuse on your own data

ProDatiq records each decision, so you can count the new parts avoided and apply your own figure for the effort of creating one. We would rather you measured that than take a percentage from us.

## See it working

Ask for a demonstration at [www.athivex.com](https://www.athivex.com). It costs nothing, carries no obligation and needs none of your data.

---

#PLM #BOM #CADtoBOM #STEPFiles #PartReuse #DuplicateParts #EngineeringBOM #ProductDevelopment #Manufacturing #ProDatiq #BOMMaestro #ATHIVEX
