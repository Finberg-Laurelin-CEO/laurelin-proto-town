# Laurelin at Proto-Town, Texas

A phased facility proposal by **Joseph Finberg, CEO of Laurelin Technologies** · PT-01 · Revision F · 16 December 2026

[Open the 29-sheet ARCH D set](Drawings/Laurelin_PT01_F_ARCH_D.pdf) · [Download the PDF](https://raw.githubusercontent.com/Finberg-Laurelin-CEO/laurelin-proto-town/main/Drawings/Laurelin_PT01_F_ARCH_D.pdf) · [Download all drawings and CAD](https://github.com/Finberg-Laurelin-CEO/laurelin-proto-town/archive/refs/heads/main.zip)

I’d like to explore a smaller space we can use first and a custom facility that can grow with Laurelin. The near-term question is whether an existing **3,000–5,000 sq ft** building could accommodate prototype work, a large door, offices, clean work areas and an electric forklift. The drawings explore a separate, purpose-built option.

**For discussion only.** No parcel, service capacity, financing, equipment rating, design approval or occupancy is assumed. This is an unsealed owner proposal. Do not use these files for construction, procurement, installation or operation.

![Main building with a 40-foot glazed hangar opening and separate dock](Preview/PT01.png)

## Suggested sequence

See **G006 on page 28** for the stage diagrams and [Stages.csv](Stages.csv) for dependencies. Site and technical reviews of A and B can start together. Each building needs its own approvals.

| Stage | Proposal | Decision to make |
|---|---|---|
| 00 · Immediate | Evaluate an existing 3,000–5,000 sq ft starter building | What is available now, with what power, access, cost and timing? |
| 01 · Site | Establish the parcel, grade, approaches, utility corridors and two service yards | Can the site accommodate the plan, and which services can be delivered in each stage? |
| 02 · A | Build two 7,500 sq ft floors for prototyping, CNC, clean work, ANOR III space and offices | Verify the building program and service request. Keep the upper hold area vacant. |
| 03 · B | Provide a detached 10,000 sq ft RDG-1 research building with separate service planning | Resolve siting, specialist protection, utility supply and independent approvals. Room 301 stays closed. |
| Alternate | Review the trailer and deck independently | Is overnight use allowed and appropriate here? |
| 04 · Later rounds | Retain 200 × 300 ft of land for a potential larger hangar | Revisit program, funding, infrastructure and approvals before expanding. |

The custom buildings total **25,000 gross sq ft**. The starter option, optional lodging and future land are excluded. The owner’s 2,000 A at 480 V request applies to A. B needs a separate study. Neither service is confirmed.

![Site model showing separate buildings, access, utility areas and the future land reservation](Preview/Campus.png)

## Where to look

| Question | Sheets |
|---|---|
| How would the rooms and site fit together? | A101–A103 and C101–C103 |
| What space do the door, dock and cores take? | A104, A201, A202, A301, A403, A404 and A406 |
| What is reserved for equipment and clean work? | A401, A402, A405 and A407 |
| Where are the room and opening schedules? | A601, A602 and G005 |
| How much clearance do the transport studies show? | L101 and L102 |
| What remains to be designed or verified? | M101 and G001–G004 |
| How should the work be phased and the models aligned? | G006 and G007 |

The proposed cart routes use a 24-inch horizontal comparison margin around both the modeled load and a trailing person proxy. The smallest calculated bound is about 27 inches. The comparison excludes actual steering, passing traffic, moving doors, unloading, final transfers and forklift movements. The two cleanrooms have 61.60 m² after the modeled furnishings. Including clean staging increases that to 71.57 m² before circulation and other deductions. Whether this meets the 70 m² process objective remains open.

## CAD and model exchange

| File | Intended use |
|---|---|
| [IFC4 architectural model](Laurelin_PT01_F.ifc) · [object register](IFC_register.csv) | Two buildings, three storeys, 49 program spaces and hosted door and window elements. Use this to coordinate with architectural authoring software. |
| [Campus STEP](STEP/Campus.step) · [GLB](GLB/Campus.glb) | Combined site and both buildings in common coordinates. |
| [STEP assemblies](STEP/Overlays) · [register](STEP/Overlays/Register.csv) | Seven aligned source subsets for separate editing. Choose these or the combined campus to avoid duplicate geometry. |
| [Closed leaves](STEP/Overlays/Closed_Leaves.step) · [route study](STEP/Overlays/Route_Study.md) | Optional studies. Hide the closed panels when inspecting the paths. |
| [Main building STEP](STEP/PT01.step) · [GLB](GLB/PT01.glb) | Building A with nearby site work. |
| [Exploded interior STEP](STEP/Inside.step) | Separated levels for discussion. Do not measure distances between buildings or floors here. |

STEP uses millimetres. IFC and GLB use metres. Drawings use feet and inches. The local origin is the southwest corner of building A with east, north and up positive in STEP and IFC. GLB is Y-up. The site lacks a surveyed transform. Print the PDF at 100% on 36 × 24 inch ARCH D paper. For model assumptions, start with G007.

![Interior cutaway with the two floors of A and detached building B separated for review](Preview/Inside.png)
