# Open Sap Meter

**English:** [OpenSapMeter.org](https://OpenSapMeter.org) | **Español:** [MedidorDeSavia.org](https://MedidorDeSavia.org)

Growers extract and analyze sap in the field for same-day nutrient recommendations that complement their observations, using open tools they build and repair: live-plant sap testing and low-cost leaf imaging.

We start narrow: tomatoes and nitrogen.

## Why it matters

California grows more food than most people realize. The state's farms and ranches took in $64.7 billion in 2025 and grow over three-quarters of U.S. fruits and nuts ([CDFA](https://www.cdfa.ca.gov/STATISTICS/)). California also grows about a quarter of the world's processing tomatoes ([USDA ERS](https://ers.usda.gov/media/10763/vgs-377.pdf)). In San Luis Obispo County, home to our first two test farms, the top ten crops were worth $820 million in 2025 (San Luis Obispo County Farm Bureau, from the county's 2025 crop report).

That production depends on soil and groundwater at risk:

- **Central Valley:** salt and nitrate buildup from irrigation and fertilizer has taken 250,000 acres out of production and impaired another 1.5 million ([CV-SALTS](https://www.cvsalinity.org/salt-program/)).
- **Central Coast:** the region relies on groundwater for about 90 percent of its water ([State Water Board](https://water.waterboards.ca.gov/press_room/press_releases/2021/pr20210416-ag-order.html)), and 28 percent of more than 2,600 sampled on-farm drinking wells exceeded the nitrate limit from 2012 to 2019 ([Central Coast Water Board](https://www.waterboards.ca.gov/centralcoast/water_issues/programs/ilp/docs/2025/assessment-of-interim-drinking-water-needs-and-costs.pdf)). Fertilizer is the predominant source ([technical memo](https://water.waterboards.ca.gov/centralcoast/water_issues/programs/ilp/docs/2025/gw-quality-tech-memo.pdf)).

Affordable plant-level checks let growers stop over-applying.

## Who it's for

- Small, mid-sized, commercial, conventional, organic, and regenerative growers on farms, orchards, vineyards, ranches, and dairies who want frequent, affordable plant readings
- Urban community plots
- Farmworkers and apprentices, English and Spanish speaking
- Conservation groups working to reduce nitrogen and protect soil and water
- Researchers who want open methods and data

Designed for global growers, starting with California tomatoes.

## Why sap analysis

A soil test describes the field. Sap analysis describes the plant. A few drops of sap pressed from leaves or petioles show which nutrients the plant is using, which matters when one group of plants struggles while the rest of the row does fine.

Today, sap analysis means sending samples to a commercial lab. Each test costs about $45 to $50. Testing several times across about 10 locations on a farm can reach $2,500, so most small growers go without and guess.

Nitrogen is the place to start. Overuse of nitrogen pulls salts into the topsoil, and growers often over-apply because they have no affordable way to check. Plant-level readings give growers of every size the confidence to stop over-applying.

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
- Roll a dowel or pen barrel along the petiole (leaf stem)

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

## Roadmap

Dates follow the growing season, June 2027 to May 2028.

- **June to August 2027:** test the methods narrowed in spring, three sap extraction methods and two imaging setups (camera and phone). Collect readings alongside commercial lab results at seven sites during tomato season. Publish the Phase 1 extraction review.
- **September to November 2027:** collect data through harvest. Publish the first open dataset and a draft extraction protocol.
- **December 2027 to February 2028:** scale the two-step live sap kit and imaging setup, including sourcing, at-cost pricing, bilingual build guides, and a parts list a non-specialist can follow. Start grower outreach and ship kits in January and February, when growers plan their season. Add at least six test sites, at least three in other U.S. states and three outside the United States.
- **March to May 2028:** growers use their kits with the next crop. Publish the draft extraction standard, accuracy results, known limits, and an at-cost kit design under $100.

Later, tomato assessment expands to more nutrients, and the same tools extend to other high-value crops.

## Why open

Closed farm sensors, software, and equipment can lock growers out of their own data and repairs, and lab testing means shipping samples and waiting. Open tools that growers build, repair, and read the same day make growers the primary decision makers, with readings that confirm what they see.

We hear that open-source farm tools are too difficult. Current technology and hardworking growers can accomplish more than we are led to believe.

## How we work

- **Open by design:** designs, code, protocols, and results are published here.
- **At cost:** kits and build guides are offered through a nonprofit public-good pathway, with no profit motive.
- **Growers own their data:** readings stay on the grower's device or laptop, in open formats the grower controls.
- **Tested with working growers:** testing is under way at two Central Coast farms. A nursery joins in March 2027 and four more farms in May, for seven sites in California, with at least six more planned in other U.S. states and outside the United States.
- **Test sites on a map:** we use Google Earth Pro to show where test sites are, at the level of detail each grower approves.
- **Bilingual:** materials are published in English and Mexican Spanish.

## Get involved

- **Growers:** host a test row, try a method, or tell us what you need to know about your plants.
- **Builders:** suggest extraction tools, improve the imaging setup, or review our protocols.
- **Labs:** serve as a reference partner for comparison testing.
- **Researchers and community plots:** use the methods and data, and share what you find.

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
