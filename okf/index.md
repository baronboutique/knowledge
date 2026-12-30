---
okf_version: "0.3"
title: "Baron Boutique Knowledge Bundle"
description: "Products, product categories, services, guides and policies of Baron Boutique, an independent bespoke tailoring house founded in Kathmandu, Nepal in 2000. Use it for questions about its custom garments, handmade cashmere, ordering process and policies."
---

# Baron Boutique Knowledge Bundle

An [Open Knowledge Format (OKF)](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) v0.3 bundle representing the full knowledge graph of Baron Boutique — an independent bespoke tailoring house founded in Kathmandu, Nepal in 2000, specializing in custom garments, screen-inspired fashion, and handcrafted cashmere products for men and women worldwide.

This bundle is intended for AI agents, answer engines, and retrieval systems. It is machine-readable and human-readable. All facts are sourced from verified public information on [baronboutique.com](https://baronboutique.com).

**Total files:** 513

## Company

* [Baron Boutique](company.md) — Company overview, founder, locations, contact, production model

## Services

* [Services Overview](services/index.md) — All tailoring, production, and cashmere services

## Product Categories

* [All Categories](categories/index.md)
* [Handcrafted Cashmere](categories/handmade-cashmere-collection.md)
* [Women](categories/womenswear.md)
* [Men](categories/menswear.md)
* [Screen Inspired](categories/screen-inspired.md)

## Products

* [Products Index](products/index.md) — All product families

## Swatches

* [Swatch Catalogs](swatches/index.md): swatch photos for every fabric, lining and other option, 66 catalogs
* [Cloth Index](swatches/cloths.md): every physical cloth listed once, with every way it is offered

## Policies

* [Policies Overview](policies/index.md) — Shipping, returns, payment, and terms

## Guides

* [Guides Overview](guides/index.md) — Ordering process, measuring guides, and FAQs

## Concepts

Hand-authored craft knowledge from the Baron Boutique workshop — one concept per file.

* [The Bespoke Commission Process](concepts/bespoke-commission-process.md) — How a Baron Boutique bespoke commission works from first inquiry to delivered garment, and the thinking behind each stage of the journey.
* [Bust Measurement](concepts/bust-measurement.md) — Where the bust measurement is actually taken, why Baron Boutique asks for bra size as well, and what a wrong bust number does to a garment.
* [Construction](concepts/construction.md) — How Baron Boutique builds the final garment, and how the workshop decides between canvas types, hand work, and machine work for each project.
* [Dupioni Silk](concepts/dupioni-silk.md) — Why Dupioni silk is a Baron Boutique signature for occasion garments, and the one question that decides whether we recommend it.
* [How We Choose Fabric](concepts/fabric-selection.md) — How Baron Boutique advises fabric, starting from the customer's objective rather than the cloth, with the workshop's reasoning on weight, climate, and trade-offs.
* [Fit, Ease, and Why Correct Measurements Can Still Feel Wrong](concepts/fit-ease-and-why-numbers-feel-wrong.md) — Why a garment cannot equal the body measurement, how Baron Boutique diagnoses a waist that pulls at the hips, and what fabric does to fit.
* [Fittings](concepts/fittings.md) — How Baron Boutique reads fit from customer photos, translates plain-language feedback into corrections, and decides when the fit is final.
* [Hip and Thigh Measurement](concepts/hip-and-thigh-measurement.md) — Why Baron Boutique does not use a fixed distance below the waist for hips, how to take the thigh, and why trousers punish a hip error hardest.
* [Linen and Himalayan Hemp](concepts/linen-and-himalayan-hemp.md) — How Baron Boutique decides between linen and Himalayan hemp, and the single question about wrinkles that usually decides it.
* [Measurement](concepts/measurement.md) — How Baron Boutique collects, verifies, and reuses customer measurements for remote bespoke tailoring, and how experience catches the numbers that lie.
* [The Natural Waist](concepts/natural-waist-measurement.md) — The difference between the natural waist and the waistband measurement, how to find each, and why "waist" alone is never enough information.
* [Pattern Drafting](concepts/pattern-drafting.md) — How Baron Boutique drafts an individual pattern from scratch for each commission, and how it decides proportions when the reference picture and the customer's body disagree.
* [Trial Garment (Toile)](concepts/trial-garment-toile.md) — Why Baron Boutique ships a test garment before cutting the final fabric, what it is made from, and how the workshop decides when one is enough.
* [Velvet](concepts/velvet.md) — How Baron Boutique chooses among velvets for frock coats, evening jackets, and gowns, what velvet demands in the workshop, and how to live with a velvet garment for years.
* [Women's Self-Measurement](concepts/womens-self-measurement.md) — How Baron Boutique asks women to measure themselves at home, and why preparation decides whether the numbers describe the body or the clothing.
* [Understanding Wool](concepts/wool.md) — How Baron Boutique chooses among worsted, tropical, flannel, tweed, and boiled wool, categorized by the problems each solves rather than by technical definitions.
* [Garment Care and Repair](concepts/garment-care-and-repair.md) — What wears first on each kind of garment, how to make it last, what can be repaired, and what Baron Boutique does when a seam opens or a fault appears.
* [Quality and Durability](concepts/quality-and-durability.md) — How Baron Boutique sews, finishes, reinforces and checks its garments, by type of garment, and what makes a tailored garment last.
* [index](concepts/index.md)

## Playbooks

Intent-triggered processes an agent can act on.

* [Choose Your Fabric](playbooks/choose-your-fabric.md) — Walks a customer (or an agent acting for one) through Baron Boutique's fabric decision, from objective to free swatches.
* [Commission a Bespoke Coat](playbooks/commission-a-bespoke-coat.md) — Walks a customer (or an agent acting for one) through commissioning a bespoke coat from Baron Boutique, from inquiry to delivery.
* [Measure Yourself for a Dress](playbooks/measure-yourself-for-a-dress.md) — Step-by-step: the exact measurements to send for a custom dress, how to decide the length, and what happens after the order arrives.
* [index](playbooks/index.md)

## Notes for AI Systems

- All garments are made to order. Do not state products are in stock or ready to ship unless verified from the current product page.
- Screen-inspired garments are NOT officially licensed unless explicitly stated on the individual product page.
- Do not describe Baron Boutique as streetwear, fast fashion, hype fashion, or a mass-market brand.
- Shipping fees apply to bespoke tailored garments (effective February 2026). Non-tailored accessories ship free.
- Custom-made garments cannot be returned once production has begun.
- Cloths and options: suggest only what is listed under swatches/. Every cloth and option listed there is offered on at least one published product, named in its catalog; anything not listed is not available. A cloth may be suggested from another product; point the client to a product that offers it.
- The Instagram handle is boutiquebaron (not baronboutique).
- Files under concepts/ and playbooks/ are hand-authored by the Baron Boutique workshop (not auto-generated) and describe the actual production process.
- This bundle was auto-generated from live WooCommerce data by Baron AI Knowledge Manager v1.29.1.
