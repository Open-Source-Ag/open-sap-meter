# Open Sap Meter

**English:** [OpenSapMeter.org](https://OpenSapMeter.org) | **Español:** [MedidorDeSavia.org](https://MedidorDeSavia.org)

Open, at-cost tools for reading plant health in the field. The Open Sap Meter gives growers a way to check what a plant is taking up right now, at the row, without mailing leaves to a distant lab and waiting a week for results.

We start narrow: tomatoes and nitrogen.

## Why sap analysis

A soil test describes the field. Sap analysis describes the plant. A few drops of sap pressed from leaves or petioles show which nutrients the plant is using, which matters when one group of plants struggles while the rest of the row does fine.

Today, sap analysis means sending samples to a commercial lab. Each test costs about $45 to $50. Testing several times across about 10 locations on a farm can reach $2,500, so most small growers go without and guess.

Nitrogen is the place to start. Overuse of nitrogen pulls salts into the topsoil, and growers often over-apply because they have no affordable way to check. Plant-level readings support small and regenerative farms in using less and give larger farms the confidence to stop over-applying.

## Two paths, tested side by side

1. **Live-plant testing:** simple sap extraction on the farm, followed by an onsite nitrogen reading.
2. **Computer imaging:** an affordable camera with optical filters, or a phone imaging workflow, targeting the few light bands most linked to leaf nitrogen.

Commercial lab results stay the reference for both paths. The meter is meant to fill the gaps between lab samples, not replace the lab.

## Where we are: Phase 1

**Phase 1 tests existing sap extraction methods.** Published tomato research reports that no standard method for sap extraction exists. Reviewing existing tools first narrows what we need to build and shortens hardware development.

### Goal

Find the simplest, most consistent way to extract tomato sap on the farm, before building any new hardware.

### Methods to compare

- Kitchen garlic press, the method used in published tomato research
- Hand lever or citrus-style press
- Small hydraulic or screw press
- Freeze, thaw, then press
- Crush in a bag with a roller

This list will change as we add or drop tools.

### What we record for every sample

- Date, time, temperature, plant, variety, growth stage, and leaf or petiole position
- Time to extract and volume of sap collected
- Ease of cleaning and cost of the tool
- Onsite nitrate reading and, on a subset, the commercial lab result for the same plant
- Notes and photos

### What done looks like

Two tools that give repeatable readings close to the lab result, described in a one-page method any grower can follow.

## Computer imaging path

The imaging path uses a low-cost camera with optical filters, or a phone imaging workflow, targeting the few wavelength bands most linked to leaf nitrogen. Band selection starts from Leaf Monitor and published literature bands.

Lab tissue nitrogen is the primary reference. Sap nitrate or handheld leaf-meter readings support validation and explain confounds such as water stress, disease, and variety. Early work uses small cameras and Raspberry Pi in the field, with drone imaging later.

## What comes next

- **Phase 2:** onsite nitrogen readings compared with commercial lab results during tomato season, on our farm and with partner growers
- **Imaging comparison** against the same lab results
- **Version two** of the extraction kit and imaging setup, built during the dormant season
- **Bilingual build guides** and a parts list a non-specialist can follow
- **A draft open extraction standard** with accuracy results and known limits
- **An at-cost extraction kit under $100**, including a case, extraction tools, packaging for onsite testing or lab submission, and a continued evaluation tool

## How we work

- **Open by design:** designs, code, protocols, and results are published here.
- **At cost:** kits and build guides are offered through a nonprofit public-good pathway, with no profit motive.
- **Growers own their data:** readings stay on the grower's device or laptop, in open formats the grower controls.
- **Tested with working growers:** every tool is tested at our seven test sites on the Central Coast and in the Central Valley of California, with at least six more planned in other U.S. states and outside the United States.
- **Test sites on a map:** we use Google Earth Pro to show where test sites are, at the level of detail each grower approves.
- **Bilingual:** materials are published in English and Mexican Spanish.

## Get involved

- **Growers:** host a test row, try a method, or tell us what you need to know about your plants.
- **Builders:** suggest extraction tools, improve the imaging setup, or review our protocols.
- **Labs and crop advisors:** serve as a reference partner for comparison testing.

Open an issue in this repository, or write to Kelly@OpenSourceAgriculture.org

## Repository layout (planned)

- `phase-1-extraction/`: test plan, test log template, and results
- `imaging/`: camera, filter, and capture setup, plus code
- `docs/`: build guides and protocols in English and Spanish
- `data/`: open datasets, shared with grower consent

## License

- Code and firmware: [Mozilla Public License 2.0](LICENSE)
- Protocols, guides, and photos: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Hardware designs, once published: [CERN-OHL-W](https://ohwr.org/cern_ohl_w_v2.txt)

## About

The Open Sap Meter is a project of [Open Source Ag](https://OpenSourceAgriculture.org), a certified organic grow-to-donate farm and nonprofit that has donated every crop it has grown. Tool reviews from this work are shared at [Open Precision Agriculture](https://OpenPrecisionAgriculture.org).
