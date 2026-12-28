---
title: Why procurement can't read your CAD tree
slug: why-procurement-can-t-read-your-cad-tree
date: '2026-12-28T13:22:13.899Z'
updatedAt: '2026-12-28T13:22:13.899Z'
updatedBy: athi Vex
updatedByPhoto: >-
  https://lh3.googleusercontent.com/a/ACg8ocIMeEw0dphZ6QUr3wUhYtuZSSeWWo3IcZ5Z_tW_OIxhuZAhqQ=s96-c
description: >-
  Why a CAD tree is not an EBOM

  An Engineering Bill of Materials (EBOM) defines what the product is. A CAD
  tree records how the model was put together. The two answer different
  questions:

  - 

  **Purpose:** the CAD tree positions geometry. The EBOM defines the product for
  costing, change control and release.

  - 

  **Part identity:** the CAD tree often relies on file names. The EBOM needs
  governed part numbers.

  - 

  **Purchased items:** the CAD tree may show a supplier's internal parts. The
  EBOM shows one item to buy.

  - 

  **Quantities:** the CAD tree counts whatever was modelled. The EBOM must state
  what one finished unit needs.
tags:
  - contact
  - bommaestro
  - athivex
  - billofmaterials
  - steptobom
  - ebom
  - mbom
  - servicebom
  - cad
  - plm
  - hardwareengineering
  - manufacturing
cover: >-
  https://raw.githubusercontent.com/athivex-2026/blog-files/main/assets/images/1798452902014-1-step-to-plm-bom-guide.png
canonical: https://athivex.com//blog/why-procurement-can-t-read-your-cad-tree
seoTitle: Why a CAD tree is not an EBOM
seoDescription: >-
  #BOMMaestro #ATHIVEX #BillOfMaterials #STEPtoBOM #EBOM #MBOM #ServiceBOM #CAD
  #PLM #HardwareEngineering #Manufacturing
seoKeywords:
  - parts
  - tree
  - ebom
  - part
  - names
  - bommaestro
  - items
  - assemblies
  - assembly
  - mbom
status: published
---

![1798452902014 1 step to plm bom guide](https://raw.githubusercontent.com/athivex-2026/blog-files/main/assets/images/1798452902014-1-step-to-plm-bom-guide.png)
## Why procurement can't read your CAD tree (and how to fix it)

The design is approved, the interference checks pass and the STEP file is on the server. Then procurement asks a simple question: "What exactly do we need to buy?" Nobody can answer it from the CAD tree.

This happens because **a CAD assembly is organised for geometry, not for manufacturing**. Someone has to turn one into the other. In many companies that someone is an engineer with a spreadsheet, and the work starts again with each revision.

## 1. The problem with raw CAD assemblies

Designers build an assembly to manage mates, packaging and clearances. That structure makes sense inside the CAD system. Outside it, four problems show up quickly:

- **Names that mean nothing downstream.** Supplier models and legacy parts arrive with cryptic file names, duplicates or missing attributes.
- **Grouping that suits the screen.** Parts are often nested so they are easy to move or hide, not because they are bought or built together.
- **Missing items.** Grease, adhesive, paint, labels and firmware are rarely modelled, yet the product cannot ship without them.
- **Too much detail.** A purchased motor may arrive as dozens of internal bodies when the buyer needs one line.

## 2. Why a CAD tree is not an EBOM

An Engineering Bill of Materials (EBOM) defines what the product is. A CAD tree records how the model was put together. The two answer different questions:

- **Purpose:** the CAD tree positions geometry. The EBOM defines the product for costing, change control and release.
- **Part identity:** the CAD tree often relies on file names. The EBOM needs governed part numbers.
- **Purchased items:** the CAD tree may show a supplier's internal parts. The EBOM shows one item to buy.
- **Quantities:** the CAD tree counts whatever was modelled. The EBOM must state what one finished unit needs.

Export the tree directly into a PLM system and you have moved the clutter, not removed it.

## 3. Sort standard, catalogue and proprietary parts first

Before you restructure anything, decide what each part is.

1. **Standard parts** are fasteners, washers, bearings and other DIN or ISO items. They belong in a shared library, not in the custom drawing cycle.
2. **Catalogue parts** are motors, valves, sensors and similar items bought from a supplier. Each should be one purchasable line.
3. **Proprietary parts** are the brackets, housings and frames you design. They need drawings, revision control and a make-or-buy decision.

The order matters. Once standard and catalogue parts are set aside, the make-or-buy discussion covers only the parts that deserve it. Listing standard parts by size also exposes needless variety, such as three screw lengths where one would do.

## 4. Organise parts into functional modules

Next, group the parts the way engineers talk about the product: engine, transmission, chassis, electrical. A module-wise EBOM gives each group a clear owner and makes it easier to see what a change affects.

This is also the time to look for duplicates. Two subassemblies with different names and identical contents may be one design that should be shared.

## 5. Derive the MBOM and the Service BOM

The same parts now need two more views.

The **Manufacturing BOM (MBOM)** follows the build order: child assemblies first, then sub-assemblies, then the main assembly. A functional module such as "Lighting" may never exist as a physical unit on the shop floor, so it should not appear there as a part.

The **Service BOM** answers the questions of the people who maintain the product. Which parts wear out? Which are replaced as a unit? Which are sold as a kit?

When all three views come from one classified structure, they are far easier to keep in agreement.

## 6. Prepare the data for PLM

Before you import anything, check that:

- every line has a real part number, not a temporary ID from the CAD export
- parent, child and quantity are explicit for every relationship
- purchased assemblies are collapsed into single items
- items that were never modelled have been added
- an engineer has reviewed the classification

## 7. Where BOMMaestro fits

[BOMMaestro](https://www.athivex.com/products/bommaestro) was built for this step between CAD and PLM. It reads a nested STEP assembly (AP203, AP214 or AP242) and helps your team work through the sequence above:

- **Classify with evidence.** Each part starts as "Unknown". BOMMaestro proposes a type and shows why. Your engineers make the final call.
- **Standardise.** DIN and ISO numbers are picked out of part names and listed with sizes and total quantities.
- **Structure.** You define the modules, and the build-order MBOM and colour-coded Service BOM follow from them.
- **Export.** Indented lists and parent-child pairs come out in CSV or Excel, ready to map to ProDatiq PLM or another PLM system.

It runs locally on a Windows laptop or an internal server, so your CAD data is not uploaded to a cloud.

It also has limits you should know about. Proposals depend heavily on part names, so a file full of meaningless names will produce fewer of them. Assemblies split across several STEP files are not supported yet. The MBOM is a starting structure, and routings and formal release still belong in your PLM.

## See it on your own assembly

The quickest test is a STEP file you already know well. Bring one to a live demonstration, or use our sample file if yours is confidential. There is no cost and no obligation.

[Request a BOMMaestro demo](https://www.athivex.com/#contact)

#BOMMaestro #ATHIVEX #BillOfMaterials #STEPtoBOM #EBOM #MBOM #ServiceBOM #CAD #PLM #HardwareEngineering #Manufacturing
