# Open Sap Meter Phase 1: Sap Extraction Review

**Status, December 2026:** Draft. Phase 1 reviews existing, affordable ways to extract plant sap before we build any new hardware.

**Crop and nutrient focus:** Tomato petiole sap, nitrate nitrogen first, with potassium alongside.

## Why we start with extraction

Every sap reading depends on how the sap came out of the plant. If two growers squeeze leaves from the same plant with different tools, they can get different numbers. If one grower squeezes tomato plants a few feet apart, they can get different numbers. Before we design a meter, we want to know which simple, low-cost extraction method gives repeatable readings that come close to a lab result. We test different brands of the same tool type and multiple tool types.

Reviewing the tools growers and researchers already use shortens our hardware development. We build where existing options fall short.

## Our approach: retest what published research tried

We retest the extraction methods that published research has already tried, under field conditions, before we design anything new. Our results then build on that work, and when someone asks whether we tried a method they read about, the answer is in our test log.

## Tomatoes first, then more crops

Tomato is the first crop because it is the focus of our grow-to-donate farm and our partner growers. As we narrow down reliable methods for tomato, the same tools, protocol, and test log extend to other high-value crops. Crops already studied in the research we cite include:

- **Cucumber and lettuce** ([Rauf et al., 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13470092/))
- **Broccoli** ([Santa Cruz et al., 2025](https://www.mdpi.com/2073-4395/15/11/2572))
- **Potato** ([Rosen et al., 1996](https://journals.ashs.org/downloadpdf/view/journals/hortsci/31/7/article-p1173.pdf))

Crops grown at our test sites, including vineyards and orchards, will be added to this list as each site joins.

## What published research tells us

1. **There is no standard extraction method.** A 2026 study comparing five extraction methods in tomato, cucumber, and lettuce states that "there is no standardized protocol for sap extraction methods across crops and individual nutrients" ([Rauf et al., Scientific Reports, 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13470092/)). A 2021 review reached the same conclusion about sample collection, tissue type, pressing equipment, and extraction ([Horticulturae review, 2021](https://pdfs.semanticscholar.org/c2da/9284b5a9e68c13c6c74984b615bceb64a016.pdf)).
2. **The kitchen garlic press is the most common field tool.** University of Florida Extension guidance for vegetable petiole sap testing uses a garlic or lemon press, with readings taken within one or two minutes of pressing ([UF/IFAS, Plant Petiole Sap-Testing for Vegetable Crops](https://ask.ifas.ufl.edu/publication/CV004/pdf)). Washington State University's tomato guide adds a plastic hammer and plastic bag as an option ([WSU Extension FS319E](https://wpcdn.web.wsu.edu/extension/uploads/sites/25/FS319E.pdf)).
3. **The tool changes the reading.** A 2025 study compared a citrus squeezer, a potato press, a garlic press, a juicer, and a garlic grinder on broccoli petioles. Nitrate means differed by up to 10.59 mmol per liter between methods, and the authors note that differences this size are "sufficient to change nutrient diagnoses and, consequently, fertilizer decisions." Potassium did not differ significantly between methods. Garlic presses yielded about three times more sap per gram than the citrus squeezer ([Santa Cruz et al., Agronomy, 2025](https://www.mdpi.com/2073-4395/15/11/2572)).
4. **The same authors call for a standard device.** They suggest a purpose-built extraction device, a hydraulic press with defined pressure and sample positioning, or a widely available commercial device ([Santa Cruz et al., 2025](https://www.mdpi.com/2073-4395/15/11/2572)). This is the gap an open, at-cost tool can fill.
5. **Simple crushing was the fastest and cheapest method.** In the 2026 study, tissue crushing with a stainless-steel garlic press took about 20 minutes of active labor per sample and needed no reagents. Tomato results were mixed, and the authors recommend crop-specific calibration and standard sampling, including the number of leaves, leaf age, growth stage, and time of day ([Rauf et al., 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13470092/)).
6. **An even simpler method has worked on tomato.** A 1987 study of greenhouse tomatoes rolled a pen barrel along the petiole to push sap directly onto a nitrate test strip. It found no significant difference from a garlic press. The rolled sap was nearly clear, while garlic press sap was green and cloudy ([Coltman, Journal of the American Society for Horticultural Science, 1987](https://journals.ashs.org/downloadpdf/view/journals/jashs/112/6/article-p922.pdf)).
7. **Freezing before pressing releases more sap.** The 2021 review notes that freezing petiole pieces breaks cells and increases the nitrate and potassium released on pressing, while other studies press fresh tissue right away ([Horticulturae review, 2021](https://pdfs.semanticscholar.org/c2da/9284b5a9e68c13c6c74984b615bceb64a016.pdf)).
8. **Handheld meters track lab results when used carefully.** In a study of 1,182 diluted petiole sap samples across six greenhouse vegetable crops, a LAQUAtwin nitrate meter closely matched laboratory analysis (R² of 0.927). Undiluted sap and worn sensors reduced accuracy ([Agronomy, 2021](https://www.mdpi.com/2073-4395/11/5/819)). In potato, undiluted sap read 90 to 120 mg per liter higher on a Cardy nitrate meter than on lab methods ([Rosen et al., HortScience, 1996](https://journals.ashs.org/downloadpdf/view/journals/hortsci/31/7/article-p1173.pdf)).
9. **Tomato sap targets already exist.** UF/IFAS publishes fresh petiole sap sufficiency ranges for field tomato by growth stage, starting at 1,000 to 1,200 ppm nitrate nitrogen at first buds ([UF/IFAS CV004](https://ask.ifas.ufl.edu/publication/CV004/pdf)). These ranges assume the UF sampling method, so our method has to match it before we compare against them.

## Methods we will compare

All methods use the same chopped, mixed petiole sample, divided evenly, so the only difference is the tool.

1. **Stainless-steel garlic press.** The extension standard and our baseline. Rauf et al. found tissue crushing the most affordable and field-feasible of the five methods they tested, though its agreement with lab analysis depended on the crop ([Rauf et al., 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13470092/)).
2. **Lemon or citrus press.** Named in UF guidance. Expect less sap per gram.
3. **Plastic bag and roller or mallet.** From the WSU tomato guide. The lowest-cost option, with nothing to buy beyond a bag.
4. **Roll method.** Roll a dowel or pen barrel along the petiole directly onto the meter or strip. Produces the cleanest sap with the fewest tools.
5. **Freeze, thaw, then garlic press.** Tests whether a home freezer gives more sap or more consistent readings, and whether the extra step is practical on a farm.
6. **Small bottle-jack or screw press.** A low-cost version of the research hydraulic press, and the most likely starting point for an open press design, with set pressure and sample position.

As a long term side note: We target growers challenged by weather conditions and controlling cost. We consider these "edge use case" contexts as exploration toward grower needs in Africa, Southeast Asia, and other climate-change locations.

## Methods we are not testing in Phase 1

Ether, potassium chloride, and ammonium acetate extractions, and grinding in liquid nitrogen, need reagents, fume hoods, or lab equipment. They are not practical for small and mid-size growers ([Rauf et al., 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13470092/)).

## How we read the sap

- **Nitrate and potassium:** handheld ion meters (LAQUAtwin nitrate and potassium). Calibrate at the start of each session and again every six to eight readings, as UF/IFAS recommends ([UF/IFAS EP081](https://ask.ifas.ufl.edu/publication/EP081/pdf)).
- **Dilution:** test each method both undiluted and diluted, since dilution improved agreement with lab results in the studies above.
- **Nitrate test strips:** a lower-cost reader. We will also photograph each strip with a phone to test whether a camera can read strip color reliably.
- **Brix refractometer (optional):** sugar content, which the 2025 broccoli study also found varied by extraction method.

## Lab reference

Lab results are the reference every method is judged against. The lab sample must use the same tissue we press.

- **Fresh petiole sap analysis** is the closest match to our field method. Cornell's lab lists fresh plant tissue sap nitrate and ammonium analysis at $20 to $25 per sample ([Cornell Soil Health submission form](https://www.css.cornell.edu/extension/soil-health/Form-P.pdf)).
- **Commercial sap analysis labs** test young and old leaves separately, with the petioles removed, using their own extraction methods ([NovaCropControl sampling guide](https://www.novacropcontrol.nl/images/handleidingen/Eng/20211019_General_sampling_guide.pdf)). Because that is different tissue from petiole sap, we will use these labs for a separate comparison rather than as the reference for petiole methods.

## Phase 1 test protocol

**Sampling** (following [UF/IFAS EP081](https://ask.ifas.ufl.edu/publication/EP081/pdf)):

- For tomato, take the petiole from the most recently matured leaf, usually the fifth or sixth leaf from the tip, with the leaflets stripped off.
- Sample in the early morning, at the same time each day, from dry leaves.
- Collect at least 25 petioles per sampling area, chop them into pieces about half an inch long, and mix.

**Splitting:** divide the mixed sample into equal portions by weight, one per method, plus one portion for the lab.

**Repeats:** run each method three times per sample.

**Timing:** read within one to two minutes of pressing.

**Record for every run:**

- Sample ID, date, time, site, air temperature, variety, growth stage, and leaf position
- Method, tissue weight, sap volume, and time from start to reading
- Nitrate, potassium, and Brix readings, undiluted and diluted
- Meter calibration time and standard readings
- Ease of cleaning, tool cost, and any problems
- Photos of the leaf, the setup, and the sap

**Sites:** seven test sites, including our farm in San Miguel on the Central Coast and Turlock in the Central Valley, covering different growing conditions. At least six more are planned: three in other U.S. states and three outside the United States.

**Site map:** we will use Google Earth Pro to show test site locations visually, at the level of detail each grower approves.

## What done looks like

- Two methods that give repeatable readings close to the lab result
- A one-page, bilingual method any grower can follow
- A clear starting specification for the Open Sap Meter press
- All data, photos, and notes published in this repository

## Starting setup

- We begin with one slicer and one paste tomato variety.
- We are set up with one San Luis Obispo, CA and one Turlock, CA commercial lab.
