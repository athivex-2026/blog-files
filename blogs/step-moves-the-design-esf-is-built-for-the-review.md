---
title: STEP Moves the Design. ESF Is Built for the Review.
slug: step-moves-the-design-esf-is-built-for-the-review
date: '2026-12-30T10:04:21.326Z'
updatedAt: '2026-12-30T10:04:21.326Z'
updatedBy: athi Vex
updatedByPhoto: >-
  https://lh3.googleusercontent.com/a/ACg8ocIMeEw0dphZ6QUr3wUhYtuZSSeWWo3IcZ5Z_tW_OIxhuZAhqQ=s96-c
description: >-
  A supplier opens your 3D model and sees a tolerance note floating near two
  parts. Which part does it belong to? The software highlights one of them. The
  supplie
tags:
  - esf
  - athivex
  - jatayu3d
  - 3dmodel
  - cad
  - 3dviewer
  - pmi
  - step
  - jt
  - designreview
  - modelbaseddefinition
  - digitalengineering
  - manufacturing
  - makeinindia
cover: >-
  https://raw.githubusercontent.com/athivex-2026/blog-files/main/assets/images/1798623982079-7-esf-3d-format-for-review.png
canonical: https://athivex.com//blog/step-moves-the-design-esf-is-built-for-the-review
seoTitle: ESF a new format for Engineering model
seoDescription: >-
  A supplier opens your 3D model and sees a tolerance note floating near two
  parts. Which part does it belong to? The software highlights one of them. The
  supplie
seoKeywords:
  - format
  - part
  - file
  - today
  - developer
  - step
  - next
  - information
  - geometry
  - reviewer
status: published
---

![1798623982079 7 esf 3d format for review](https://raw.githubusercontent.com/athivex-2026/blog-files/main/assets/images/1798623982079-7-esf-3d-format-for-review.png)
A supplier opens your 3D model and sees a tolerance note floating near two parts. Which part does it belong to? The software highlights one of them. The supplier trusts it and quotes accordingly.

What if the software was only guessing?

A 3D file can look perfect on screen and still mislead the person reading it. That is the problem we want to address with **ESF**, the 3D model format from ATHIVEX.

## Good formats, different jobs

Established 3D formats are not bad. Each was made for a purpose:

- **STEP** is the international standard for exchanging product data between engineering systems. [AP242](https://www.iso.org/standard/84300.html) covers design, tolerances, manufacturing planning and long-term archiving.
- **JT** is an [ISO standard](https://www.iso.org/standard/89233.html) for viewing lightweight CAD geometry and product manufacturing information.
- **STL** describes the surface of a shape as triangles. It is simple and widely used in 3D printing, but it carries little beyond the shape.
- **glTF** is designed to [load 3D scenes efficiently](https://www.khronos.org/gltf/) in applications and on the web.

ESF does not try to replace all of these. It starts from a different question: **what does a reviewer need in order to trust what is on the screen?**

## What "next generation" means to us

It would be easy to call a format next generation because it is smaller or faster. We are not making that claim, because results depend on the model, the exporter and the computer. For us, the next step is a format and a viewer that are open about what they know and what they do not.

**1. A link is a link, and a guess is a guess.** Dimensions, datums, tolerances and notes are together called PMI (product and manufacturing information). When an annotation names its part explicitly, ESF handling in our viewer keeps that link. When two parts share a name, or a name matches only partly, the match is not accepted as reliable.

**2. Missing information stays visible.** If an annotation has no known position, it is not quietly placed at the model's origin as if it belonged there. When a file is opened, warnings tell the reviewer about incomplete or unsupported content.

**3. Every part needs its own identity.** Two bolts with the same display name are not always the same part. Tools that write ESF are asked to use stable identities instead of display names, along with the source units and the intended scope of the assembly.

**4. Geometry and structure are reviewed together.** In Jatayu 3D, you can find a component in the structure tree or the BOM, select it and see it highlighted in the model.

**5. A file can be checked before it is shared.** The experimental developer kit includes a validator and sample files, so problems can be found before a customer or supplier finds them.

## A simple example

Imagine a pump assembly with four identical-looking brackets. One has a tighter tolerance because it carries the motor.

If the tolerance note is attached by name alone, a viewer may highlight any of the four. With an explicit part reference, the reviewer sees the correct bracket. If that reference is missing, the right answer is "not confirmed", so that someone goes back to the source model.

It sounds like a small difference. It is also the difference between a question asked today and a wrong part delivered next month.

## Where ESF is today

ESF is in **preview**, and we want you to know exactly what that means.

- **Working today:** opening and reviewing ESF models in approved versions of Jatayu 3D.
- **In evaluation:** an experimental developer kit with a validator. It needs an approved release before production use.
- **Not ready yet:** direct export plug-ins for SolidWorks, Siemens NX and Creo. Today, models must be prepared through an approved workflow.
- **Current limits of the developer kit:** it does not yet write exact CAD geometry, PMI content or mirrored parts, and it does not stream very large files.
- **What we are working towards:** links from annotations to individual faces, completeness reports, a stable developer interface and tested CAD plug-ins. These are priorities, not promised dates.

## When to use which format

- **Keep your native CAD file** as the authoritative design record, always.
- **Use STEP** when another engineering system needs the design data.
- **Consider ESF** when people need to open, inspect and discuss a model in Jatayu 3D.

ESF is not a tool for certifying a part. Measurements in a review file help the discussion, but the released drawing or CAD model still decides.

## Three checks before you share any 3D file

These apply to every format, including ours:

1. Compare one known dimension with the source model. This catches unit errors quickly.
2. Check the visible parts against the intended configuration and revision.
3. Write down what was left out, so the recipient does not have to guess.

## Help us shape it

A format becomes useful when it is tested on real engineering problems. If your team loses time over unclear annotations, missing parts or confusing exports, we would like to hear about it.

Tell us which CAD system you use and what goes wrong when you share a model. We will show you what ESF can handle today and what it cannot.

[See Jatayu 3D](https://www.athivex.com/products/jatayu)

#ESF #ATHIVEX #Jatayu3D #3DModel #CAD #3DViewer #PMI #STEP #JT #DesignReview #ModelBasedDefinition #DigitalEngineering #Manufacturing #MakeInIndia
