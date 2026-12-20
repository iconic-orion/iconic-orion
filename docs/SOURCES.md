# Sources & citations

The complete list of literature behind Aroma Wheel, what each source backs, and
the rules the project follows about citing. This is the GitHub-facing companion
to the in-app **Methodology → "A note on the sources"** section; the app shows
the receipts inline, this file gathers them in one place.

If you only want the bibliography, jump to [The full list](#the-full-list).

---

## How sourcing works here

Every citation in the tool does one of two jobs. Keeping them separate is the
whole point — they're different kinds of claim with different shelf lives.

1. **Odour-threshold sources** back a compound's *threshold tier* — the
   `thresholdSrc` string on each compound. These answer "how little of this can
   a person detect?" The original careful measurement is usually the canonical
   one, so these skew old (Buttery 1981, Shaw 1979) **on purpose**: later papers
   cite those values rather than re-measuring them. A 1981 threshold is often the
   primary source, not a stale one.

2. **Note→compound linkage sources** back an *edge* — the `cite` string on each
   note→compound connection. These answer "is this compound actually a driver of
   this aroma, in real samples?" This is a livelier literature: coffee thiols and
   wine polyfunctional thiols see a steady stream of 2017–2024 work, and that's
   where future citation refreshes will draw from.

A handful of sources do both jobs (e.g. Sefton et al. 2011 anchors both
β-damascenone's threshold *and* several of its note links).

### The integrity rule

> Every reference in the tool is a real paper. The project would rather show an
> old-but-real source than a fresh-looking invented one.

Two consequences worth being explicit about:

- **No fabricated citations, ever.** If a full bibliographic entry (journal,
  volume, pages) hasn't been verified, the edge carries only the short-form cite
  (`Author year`) and nothing more is asserted. The verified-full-citation
  catalog (`REFERENCES` in `index.html`) is deliberately small and conservative;
  it grows only as entries are confirmed.
- **Weights are not extracted from the papers.** The edges are *seeded* by
  real GC-MS landmarks, but the 0–1 weights themselves are normalized
  approximations — an editorial judgement about relative association strength,
  not a number lifted from a table in the cited work. The citation vouches for
  *"this compound is a real driver of this aroma,"* not for the specific weight.

### The modern compendium

The standard modern compilation that gathers threshold values together is:

> **van Gemert, L. J. (2011).** *Compilation of Odour Threshold Values in Air and
> Water* (2nd ed.). Oliemans Punter & Partners.

It gathers roughly **10,750 threshold values** drawn from **~1,780 sources**, and
is the reference work this tool's threshold *tiers* are sanity-checked against.
It is a compendium, not a primary measurement — the per-compound sources below
are the primaries; van Gemert is the cross-check.

---

## The full list

Organized by the job each source does. A source appearing in both tables does
both jobs. Short-form entries (`Author year`) are listed exactly as the tool
commits to them — no fuller bibliographic detail is asserted beyond what's been
verified.

### Verified full bibliographic entries

These are the citations with confirmed journal/volume/pages in the tool's
`REFERENCES` catalog. Rendered in full wherever the app shows a compound's
contributing-notes citations (Compounds pane and note inverse view).

| Short cite | Full reference |
|---|---|
| Acquaticci et al. 2024 | Acquaticci, L., Schouten, M.A., Angeloni, S., Caprioli, G., Vittori, S., & Romani, S. (2024). Influence of baking conditions and formulation on furanic derivatives, 3-methylbutanal and hexanal and other quality characteristics of lab-made and commercial biscuits. *Food Chemistry, 437*, 137791. https://doi.org/10.1016/j.foodchem.2023.137791 |
| Blank, Sen, Grosch 1992 | Blank, I., Sen, A., & Grosch, W. (1992). Potent odorants of the roasted powder and brew of Arabica coffee. *Zeitschrift für Lebensmittel-Untersuchung und Forschung, 195*(3), 239–245. |
| Czerny, Mayer, Grosch 1999 | Czerny, M., Mayer, F., & Grosch, W. (1999). Sensory study on the character impact odorants of roasted Arabica coffee. *Journal of Agricultural and Food Chemistry, 47*(2), 695–699. |
| Czerny & Grosch 2000 | Czerny, M., & Grosch, W. (2000). Potent odorants of raw Arabica coffee. Their changes during roasting. *Journal of Agricultural and Food Chemistry, 48*(3), 868–872. |
| Czerny et al. 2008 | Czerny, M., Christlbauer, M., Fischer, A., Granvogl, M., Hammer, M., Hartl, C., Hernandez, N. M., & Schieberle, P. (2008). Re-investigation on odour thresholds of key food aroma compounds and development of an aroma language based on odour qualities of defined aqueous odorant solutions. *European Food Research and Technology, 228*(2), 265–273. |
| Dosoky et al. 2022 | Dosoky, N.S., Poudel, A., & Satyal, P. (2022). Authentication and Market Survey of Sweet Birch (Betula lenta L.) Essential Oil. *Plants, 11*(16), 2132. https://doi.org/10.3390/plants11162132 |
| Garvey et al. 2021 | Garvey, E.C., O'Sullivan, M.G., Kerry, J.P., Milner, L., Gallagher, E., & Kilcawley, K.N. (2021). Characterising the sensory quality and volatile aroma profile of clean-label sucrose reduced sponge cakes. *Food Chemistry, 342*, 128124. https://doi.org/10.1016/j.foodchem.2020.128124 |
| Jin et al. 2018 | Jin, F., Wang, J., Regenstein, J.M., & Wang, F. (2018). Effect of Roasting Temperatures on the Properties of Bitter Apricot (Armeniaca sibirica L.) Kernel Oil. *Journal of Oleo Science, 67*(7), 813–822. https://doi.org/10.5650/jos.ess17212 |
| Miranda et al. 2021 | Miranda, T.G., Alves, R.J.M., de Souza, R.F., Maia, J.G.S., Figueiredo, P.L.B., & Tavares-Martins, A.C.C. (2021). Volatile concentrate from the neotropical moss Neckeropsis undulata (Hedw.) Reichardt, existing in the brazilian Amazon. *BMC Chemistry, 15*(1), 7. https://doi.org/10.1186/s13065-021-00736-3 |
| Poisson & Schieberle 2008 | Poisson, L., & Schieberle, P. (2008). Characterization of the Most Odor-Active Compounds in an American Bourbon Whisky by Application of the Aroma Extract Dilution Analysis. *Journal of Agricultural and Food Chemistry, 56*(14), 5813–5819. https://doi.org/10.1021/jf800382m |
| Schlutt et al. 2007 | Schlutt, B., Moran, N., Schieberle, P., & Hofmann, T. (2007). Sensory-Directed Identification of Creaminess-Enhancing Volatiles and Semivolatiles in Full-Fat Cream. *Journal of Agricultural and Food Chemistry, 55*(23), 9634–9645. https://doi.org/10.1021/jf0721545 |
| Takahashi et al. 2013 | Takahashi, M., Inai, Y., Miyazawa, N., Kurobayashi, Y., & Fujita, A. (2013). Key Odorants in Cured Madagascar Vanilla Beans (Vanilla planiforia) of Differing Bean Quality. *Bioscience, Biotechnology, and Biochemistry, 77*(3), 606–611. https://doi.org/10.1271/bbb.120842 |
| Tominaga et al. 1998 | Tominaga, T., Furrer, A., Henry, R., & Dubourdieu, D. (1998). Identification of new volatile thiols in the aroma of *Vitis vinifera* L. var. Sauvignon blanc wines. *Flavour and Fragrance Journal, 13*(3), 159–162. |
| Bartowsky & Henschke 2004 | Bartowsky, E. J., & Henschke, P. A. (2004). The 'buttery' attribute of wine—diacetyl—desirability, spoilage and beyond. *International Journal of Food Microbiology, 96*(3), 235–252. |
| Sefton et al. 2011 | Sefton, M. A., Skouroumounis, G. K., Elsey, G. M., & Taylor, D. K. (2011). Occurrence, sensory impact, synthesis, and synthetic pathways of β-damascenone and related damascone derivatives. *Journal of Agricultural and Food Chemistry, 59*(18), 9717–9746. |
| Friedman 2017 | Friedman, M. (2017). Chemistry, antimicrobial mechanisms, and antibiotic activities of cinnamaldehyde against pathogenic bacteria in animal feeds and human foods. *Journal of Agricultural and Food Chemistry, 65*(48), 10406–10423. |
| Verstrepen et al. 2003 | Verstrepen, K. J., Derdelinckx, G., Dufour, J.-P., Winderickx, J., Thevelein, J. M., Pretorius, I. S., & Delvaux, F. R. (2003). Flavor-active esters: adding fruitiness to beer. *Journal of Bioscience and Bioengineering, 96*(2), 110–118. |
| Mayer, Czerny, Grosch 2000 | Mayer, F., Czerny, M., & Grosch, W. (2000). Sensory study of the character impact aroma compounds of a coffee beverage. *European Food Research and Technology, 211*(4), 272–276. |
| Yao et al. 2021 | Yao, H., Jin, X., Feng, M., Xu, G., Zhang, P., Fang, Y., Xu, T., & Meng, J. (2021). Evolution of volatile profile and aroma potential of table grape Hutai-8 during berry ripening. *Food Research International, 143*, 110330. https://doi.org/10.1016/j.foodres.2021.110330 |
| Zhu et al. 2021 | Zhu, W., Jiang, B., Zhong, F., Chen, J., & Zhang, T. (2021). Effect of microbial fermentation on the fishy-odor compounds in kelp (*Laminaria japonica*). *Foods, 10*(11), 2532. https://doi.org/10.3390/foods10112532 |
| Gong et al. 2024 | Gong, J., Wang, X., Ni, H., & Wang, Y. (2024). The volatile compounds change during fermentation of *Saccharina japonica* seedling. *Foods, 13*(13), 1992. https://doi.org/10.3390/foods13131992 |
| Shusterman & Avila 2003 | Shusterman, D., & Avila, P. C. (2003). Real-time monitoring of nasal mucosal pH during carbon dioxide stimulation: implications for stimulus dynamics. *Chemical Senses, 28*(7), 595–601. [doi](https://doi.org/10.1093/chemse/bjg050) |
| Schieberle 1991 | Schieberle, P. (1991). Primary odorants in popcorn. *Journal of Agricultural and Food Chemistry, 39*(6), 1141–1144. https://doi.org/10.1021/jf00006a030 |
| Schieberle & Grosch 1987 | Schieberle, P., & Grosch, W. (1987). Evaluation of the flavour of wheat and rye bread crusts by aroma extract dilution analysis. *Zeitschrift für Lebensmittel-Untersuchung und -Forschung, 185*(2), 111–113. https://doi.org/10.1007/bf01850088 |
| Rohleder, Scherf, Schieberle & Koehler 2019 | Rohleder, A. R., Scherf, K. A., Schieberle, P., & Koehler, P. (2019). Quantitative analyses of key odorants and their precursors reveal differences in the aroma of gluten-free rice bread and wheat bread. *Journal of Agricultural and Food Chemistry, 67*(40), 11179–11186. https://doi.org/10.1021/acs.jafc.9b04800 |
| Hatanaka 1993 | Hatanaka, A. (1993). The biogeneration of green odour by green leaves. *Phytochemistry, 34*(5), 1201–1218. |
| Shaw 1979 | Shaw, P. E. (1979). Review of quantitative analyses of citrus essential oils. *Journal of Agricultural and Food Chemistry, 27*(2), 246–257. |
| Best et al. 2026 | Best, A.R., Liu, Y., Barbano, D.M., & Drake, M. (2026). Aroma-active compounds in brown butter. *Journal of Dairy Science*. https://doi.org/10.3168/jds.2026-29277 |
| Martín et al. 2017 | Martín, A., Hernández, A., Aranda, E., Casquete, R., Velázquez, R., Bartolomé, T., & Córdoba, M.G. (2017). Impact of volatile composition on the sensorial attributes of dried paprikas. *Food Research International, 100*, 691–697. https://doi.org/10.1016/j.foodres.2017.07.068 |
| Azcarate & Barringer 2010 | Azcarate, C., & Barringer, S.A. (2010). Effect of Enzyme Activity and Frozen Storage on Jalapeño Pepper Volatiles by Selected Ion Flow Tube—Mass Spectrometry. *Journal of Food Science, 75*(9), C710–C721. https://doi.org/10.1111/j.1750-3841.2010.01825.x |
| Luning et al. 1994 | Luning, P.A., de Rijk, T., Wichers, H.J., & Roozen, J.P. (1994). Gas Chromatography, Mass Spectrometry, and Sniffing Port Analyses of Volatile Compounds of Fresh Bell Peppers (Capsicum annuum) at Different Ripening Stages. *Journal of Agricultural and Food Chemistry, 42*(4), 977–983. https://doi.org/10.1021/jf00040a027 |
| Kim, Park & Cho 2022 | Kim, D., Park, H., & Cho, I.H. (2022). The effect of roasting on capsaicinoids, volatile compounds, and fatty acids in Capsicum annuum L. (red pepper) seeds. *Food Science and Biotechnology, 31*(2), 211–220. https://doi.org/10.1007/s10068-021-01023-6 |
| Murakami et al. 2019 | Murakami, Y., Iwabuchi, H., Ohba, Y., & Fukami, H. (2019). Analysis of Volatile Compounds from Chili Peppers and Characterization of Habanero (Capsicum chinense) Volatiles. *Journal of Oleo Science, 68*(12), 1251–1260. https://doi.org/10.5650/jos.ess19155 |
| Jørgensen et al. 2000 | Jørgensen, U., Hansen, M., Christensen, L.P., Jensen, K., & Kaack, K. (2000). Olfactory and Quantitative Analysis of Aroma Compounds in Elder Flower (Sambucus nigra L.) Drink Processed from Five Cultivars. *Journal of Agricultural and Food Chemistry, 48*(6), 2376–2383. https://doi.org/10.1021/jf000005f |
| Perfumer's Apprentice 2025 | Perfumer's Apprentice (2025). Safety Data Sheet: Blue Raspberry Flavor 15989, version 3. https://shop.perfumersapprentice.com/msds/15989.pdf |
| Perfumer's Apprentice list 15989 | Perfumer's Apprentice (accessed 2026). Component List: Blue Raspberry Flavor 15989. https://shop.perfumersapprentice.com/componentlist.aspx?sku_search=15989 |
| Perfumer's Apprentice list 308394R | Perfumer's Apprentice (accessed 2026). Component List: Ripe Banana Flavor 308394R. https://shop.perfumersapprentice.com/componentlist.aspx?sku_search=308394R |
| Perfumer's Apprentice list 602462 | Perfumer's Apprentice (accessed 2026). Component List: Banana Flavor 602462. https://shop.perfumersapprentice.com/componentlist.aspx?sku_search=602462 |
| Perfumer's Apprentice sheet 308394R | Perfumer's Apprentice (2025). Safety Data Sheet: Ripe Banana Flavor 308394R, version 5. https://shop.perfumersapprentice.com/msds/308394R.pdf |
| Steinhaus et al. 2009 | Steinhaus, M., Sinuco, D., Polster, J., Osorio, C., & Schieberle, P. (2009). Characterization of the Key Aroma Compounds in Pink Guava (Psidium guajava L.) by Means of Aroma Re-engineering Experiments and Omission Tests. *Journal of Agricultural and Food Chemistry, 57*(7), 2882–2888. https://doi.org/10.1021/jf803728n |
| Höferl et al. 2014 | Höferl, M., Stoilova, I., Schmidt, E., Wanner, J., Jirovetz, L., Trifonova, D., et al. (2014). Chemical Composition and Antioxidant Properties of Juniper Berry (Juniperus communis L.) Essential Oil. Action of the Essential Oil on the Antioxidant Protection of Saccharomyces cerevisiae Model Organism. *Antioxidants, 3*(1), 81–98. https://doi.org/10.3390/antiox3010081 |
| Spillman, Sefton & Gawel 2004 | Spillman, P.J., Sefton, M.A., & Gawel, R. (2004). The effect of oak wood source, location of seasoning and coopering on the composition of volatile compounds in oak-matured wines. *Australian Journal of Grape and Wine Research, 10*(3), 216–226. https://doi.org/10.1111/j.1755-0238.2004.tb00025.x |
| Rizzo et al. 2022 | Rizzo, P.V., Del Toro-Gipson, R.S., Cadwallader, D.C., & Drake, M.A. (2022). Identification of aroma-active compounds in Cheddar cheese imparted by wood smoke. *Journal of Dairy Science, 105*(7), 5622–5640. https://doi.org/10.3168/jds.2021-21697 |
| Lewinsohn et al. 1998 | Lewinsohn, E., et al. (1998). Histochemical Localization of Citral Accumulation in Lemongrass Leaves (Cymbopogon citratus(DC.) Stapf., Poaceae). *Annals of Botany, 81*(1), 35–39. https://doi.org/10.1006/anbo.1997.0525 |
| Warsito, Palungan & Utomo 2017 | Warsito, W., Palungan, M.H., & Utomo, E.P. (2017). Profiling study of the major and minor components of kaffir lime oil (Citrus hystrix DC.) in the fractional distillation process. *Pan African Medical Journal, 27*, 282. https://doi.org/10.11604/pamj.2017.27.282.9679 |
| Zhang, Abu-Abied et al. 2025 | Zhang, J., Abu-Abied, M., Milavski, R., Adler, C., Shachter, A., Kahane-Achinoam, T., et al. (2025). Chromosome-level assembly of basil genome unveils the genetic variation driving Genovese and Thai aroma types. *The Plant Journal, 121*(2), e17224. https://doi.org/10.1111/tpj.17224 |
| Jesenko, Vidrih & Zlatić 2025 | Jesenko, E., Vidrih, R., & Zlatić, E. (2025). Effect of long-term controlled atmosphere storage enriched with ethanol or hexanal vapour on primary and secondary aroma compounds of ‘Braeburn’ and ‘Granny Smith’ apples. *Postharvest Biology and Technology, 226*, 113563. https://doi.org/10.1016/j.postharvbio.2025.113563 |
| Chai et al. 2026 | Chai, J., Zhang, X., Cao, J., Liao, J., Yang, X., Zhang, L., et al. (2026). Machine-learning-assisted screening of key flavor compounds in pumpkins. *Journal of the Science of Food and Agriculture, 106*(12), 7474–7486. https://doi.org/10.1002/jsfa.70778 |
| Li et al. 2022 | Li, J., et al. (2022). Assessment of the ‘taro-like’ aroma of pumpkin fruit (Cucurbita moschata D.) via E-nose, GC–MS and GC-O analysis. *Food Chemistry: X, 15*, 100435. https://doi.org/10.1016/j.fochx.2022.100435 |
| Sun et al. 2010 | Sun, S.Y., Jiang, W.G., & Zhao, Y.P. (2010). Characterization of the aroma-active compounds in five sweet cherry cultivars grown in Yantai (China). *Flavour and Fragrance Journal, 25*(4), 206–213. https://doi.org/10.1002/ffj.1994 |
| Zlatić et al. 2017 | Zlatić, E., Pichler, A., Lončarić, A., Vidrih, R., Požrl, T., Hribar, J., et al. (2017). Volatile compounds of freeze-dried sour cherry puree affected by the addition of sugars. *International Journal of Food Properties, 20*(sup1), S449–S456. https://doi.org/10.1080/10942912.2017.1299175 |
| Andreu-Coll et al. 2020 | Andreu-Coll, L., Noguera-Artiaga, L., Carbonell-Barrachina, Á.A., Legua, P., & Hernández, F. (2020). Volatile composition of prickly pear fruit pulp from six Spanish cultivars. *Journal of Food Science, 85*(2), 358–363. https://doi.org/10.1111/1750-3841.15001 |
| Wu et al. 2022 | Wu, Z., Liang, G., Li, Y., Lu, G., Huang, F., Ye, X., et al. (2022). Transcriptome and Metabolome Analyses Provide Insights Into the Composition and Biosynthesis of Grassy Aroma Volatiles in White-Fleshed Pitaya. *ACS Omega, 7*(8), 6518–6530. https://doi.org/10.1021/acsomega.1c05340 |
| Jenie et al. 2024 | Jenie, R., Artanti, A., Rumiyati, R., Novitasari, D., Kusumastuti, Y., & Toriyama, M. (2024). Cytoprotective Properties of Turmeric Oil (Curcuma longa L.) on Fibroblast Cells. *Asian Pacific Journal of Cancer Prevention, 25*(11), 4005–4011. https://doi.org/10.31557/APJCP.2024.25.11.4005 |
| Ramírez-Rodrigues et al. 2011 | Ramírez-Rodrigues, M.M., Balaban, M.O., Marshall, M.R., & Rouseff, R.L. (2011). Hot and Cold Water Infusion Aroma Profiles of Hibiscus sabdariffa : Fresh Compared with Dried. *Journal of Food Science, 76*(2), C212–C217. https://doi.org/10.1111/j.1750-3841.2010.01989.x |
| Huang et al. 2025 | Huang, C., Zhang, L., Chen, X., McCourt, T.E., Wang, T., Wang, M.Y., et al. (2025). The aldehyde (ALD) locus controls C6-aldehyde production in kiwifruit and affects consumer perception of fruit aroma. *Plant Physiology, 198*(3), kiaf285. https://doi.org/10.1093/plphys/kiaf285 |
| Fricke & Schieberle 2020 | Fricke, K., & Schieberle, P. (2020). Characterization of the Key Aroma Compounds in a Commercial Milk Chocolate by Application of the Sensomics Approach. *Journal of Agricultural and Food Chemistry, 68*(43), 12086–12095. https://doi.org/10.1021/acs.jafc.0c05787 |
| Seyfried & Granvogl 2019 | Seyfried, C., & Granvogl, M. (2019). Characterization of the Key Aroma Compounds in Two Commercial Dark Chocolates with High Cocoa Contents by Means of the Sensomics Approach. *Journal of Agricultural and Food Chemistry, 67*(20), 5827–5837. https://doi.org/10.1021/acs.jafc.8b06183 |
| Liu et al. 2015 | Liu, J., Liu, M., He, C., Song, H., Guo, J., Wang, Y., et al. (2015). A comparative study of aroma-active compounds between dark and milk chocolate: relationship to sensory perception. *Journal of the Science of Food and Agriculture, 95*(6), 1362–1372. https://doi.org/10.1002/jsfa.6831 |
| Liu et al. 2022 | Liu, W., Zhang, Y., Ma, R., & Yu, M. (2022). Comparison of Aroma Trait of the White-Fleshed Peach ‘Hu Jing Mi Lu’ and the Yellow-Fleshed Peach ‘Jin Yuan’ Based on Odor Activity Value and Odor Characteristics. *Horticulturae, 8*(3), 245. https://doi.org/10.3390/horticulturae8030245 |
| Schmidberger & Schieberle 2017 | Schmidberger, P.C., & Schieberle, P. (2017). Characterization of the Key Aroma Compounds in White Alba Truffle (Tuber magnatum pico) and Burgundy Truffle (Tuber uncinatum) by Means of the Sensomics Approach. *Journal of Agricultural and Food Chemistry, 65*(42), 9287–9296. https://doi.org/10.1021/acs.jafc.7b04073 |
| Marco et al. 2024 | Marco, P., Ángeles Sanz, M., Tejedor-Calvo, E., Garcia-Barreda, S., Caboni, P., Reyna, S., & Sánchez, S. (2024). Volatilome changes during black truffle (Tuber melanosporum) ontogeny. *Food Research International, 194*, 114938. https://doi.org/10.1016/j.foodres.2024.114938 |
| Ho et al. 2017 | Ho, C.W., Lazim, A.M., Fazry, S., Zaki, U.K.H.H., & Lim, S.J. (2017). Varieties, production, composition and health benefits of vinegars: A review. *Food Chemistry, 221*, 1621–1630. https://doi.org/10.1016/j.foodchem.2016.10.128 |
| Mu et al. 2025 | Mu, C., Tang, Y., Yang, Z., Zhou, J., & Shi, B. (2025). Emission characteristics and probabilistic health risk of volatile organic compounds from leather sofa. *Journal of Environmental Sciences, 148*, 79–87. https://doi.org/10.1016/j.jes.2023.08.035 |
| Hoven et al. 2003 | Hoven, V.P., Rattanakaran, K., & Tanaka, Y. (2003). Determination of Chemical Components that Cause Mal-Odor from Natural Rubber. *Rubber Chemistry and Technology, 76*(5), 1128–1144. https://doi.org/10.5254/1.3547792 |
| Satrani et al. 2006 | Satrani, B., Aberchane, M., Farah, A., Chaouch, A., & Talbi, M. (2006). Composition chimique et activité antimicrobienne des huiles essentielles extraites par hydrodistillation fractionnée du bois de Cedrus atlantica Manetti. *Acta Botanica Gallica, 153*(1), 97–104. https://doi.org/10.1080/12538078.2006.10515524 |
| Heuberger, Hongratanaworakit & Buchbauer 2006 | Heuberger, E., Hongratanaworakit, T., & Buchbauer, G. (2006). East Indian Sandalwood and α-Santalol Odor Increase Physiological and Self-Rated Arousal in Humans. *Planta Medica, 72*(9), 792–800. https://doi.org/10.1055/s-2006-941544 |
| Song, Tahmasebi & Yu 2014 | Song, Y., Tahmasebi, A., & Yu, J. (2014). Co-pyrolysis of pine sawdust and lignite in a thermogravimetric analyzer and a fixed-bed reactor. *Bioresource Technology, 174*, 204–211. https://doi.org/10.1016/j.biortech.2014.10.027 |
| Timón et al. 2004 | Timón, M.L., Carrapiso, A.I., Jurado, Á., & van de Lagemaat, J. (2004). A study of the aroma of fried bacon and fried pork loin. *Journal of the Science of Food and Agriculture, 84*(8), 825–831. https://doi.org/10.1002/jsfa.1740 |
| Zhou et al. 2020 | Zhou, Y., Wang, Y., Pan, Q., Wang, X., Li, P., Cai, K., & Chen, C. (2020). Effect of salt mixture on flavor of reduced-sodium restructured bacon with ultrasound treatment. *Food Science & Nutrition, 8*(7), 3857–3871. https://doi.org/10.1002/fsn3.1679 |
| Blank & Grosch 1991 | Blank, I., & Grosch, W. (1991). Evaluation of Potent Odorants in Dill Seed and Dill Herb (Anethum graveolens L.) by Aroma Extract Dilution Analysis. *Journal of Food Science, 56*(1), 63–67. https://doi.org/10.1111/j.1365-2621.1991.tb07976.x |
| Zeller & Rychlik 2006 | Zeller, A., & Rychlik, M. (2006). Character Impact Odorants of Fennel Fruits and Fennel Tea. *Journal of Agricultural and Food Chemistry, 54*(10), 3686–3692. https://doi.org/10.1021/jf052944j |
| Tava 2001 | Tava, A. (2001). Coumarin-containing grass: volatiles from sweet vernalgrass (Anthoxanthum odoratum L.). *Journal of Essential Oil Research, 13*(5), 367–370. https://doi.org/10.1080/10412905.2001.9712236 |
| Harvey, Zahardis & Petrucci 2014 | Harvey, R.M., Zahardis, J., & Petrucci, G.A. (2014). Establishing the contribution of lawn mowing to atmospheric aerosol levels in American suburbs. *Atmospheric Chemistry and Physics, 14*(2), 797–812. https://doi.org/10.5194/acp-14-797-2014 |
| Saittagaroon, Kawakishi & Namiki 1984 | Saittagaroon, S., Kawakishi, S., & Namiki, M. (1984). Aroma Constituents of Roasted Coconut. *Agricultural and Biological Chemistry, 48*(9), 2301–2307. https://doi.org/10.1080/00021369.1984.10866491 |
| Xi et al. 2016 | Xi, W., Zheng, H., Zhang, Q., & Li, W. (2016). Profiling Taste and Aroma Compound Metabolism during Apricot Fruit Development and Ripening. *International Journal of Molecular Sciences, 17*(7), 998. https://doi.org/10.3390/ijms17070998 |
| Azanza, Juvik & Klein 1994 | Azanza, F., Juvik, J.A., & Klein, B.P. (1994). Relationships between sensory quality attributes and kernel chemical composition of fresh-frozen sweet corn. *Journal of Food Quality, 17*(2), 159–172. https://doi.org/10.1111/j.1745-4557.1994.tb00140.x |
| Wang et al. 2020 | Wang, D., Javed, H.U., Shi, Y., Naz, S., Ali, S., & Duan, C.-Q. (2020). Impact of Drying Method on the Evaluation of Fatty Acids and Their Derived Volatile Compounds in ‘Thompson Seedless’ Raisins. *Molecules, 25*(3), 608. https://doi.org/10.3390/molecules25030608 |
| Wysocki et al. 1997 | Wysocki, C.J., Dalton, P., Brody, M.J., & Lawley, H.J. (1997). Acetone Odor and Irritation Thresholds Obtained From Acetone-Exposed Factory Workers and From Control (Occupationally Unexposed) Subjects. *American Industrial Hygiene Association Journal, 58*(10), 704–712. https://doi.org/10.1080/15428119791012342 |
| Cepeda-Vázquez et al. 2018 | Cepeda-Vázquez, M., Rega, B., Descharles, N., & Camel, V. (2018). How ingredients influence furan and aroma generation in sponge cake. *Food Chemistry, 245*, 1025–1033. https://doi.org/10.1016/j.foodchem.2017.11.069 |
| Cameleyre et al. 2020 | Cameleyre, M., Madrelle, V., Lytra, G., & Barbe, J.-C. (2020). Impact of Whisky Lactone Diastereoisomers on Red Wine Fruity Aromatic Expression in Model Solution. *Journal of Agricultural and Food Chemistry, 68*(39), 10808–10814. https://doi.org/10.1021/acs.jafc.0c04200 |

### Odour-threshold sources

Each backs the threshold tier (`very-low` / `low` / `medium` / `high`) of one or
more compounds. Value shown is the figure quoted in the tool.

| Source | Compound(s) | Threshold quoted |
|---|---|---|
| Buettner & Schieberle 1999 | Limonene | ~10 ppb in water |
| Buttery 1981 | Linalool, myrcene, geraniol, α-pinene, ethyl butanoate, ethyl hexanoate, isoamyl acetate, furfural, vanillin, hexanal, benzaldehyde, eugenol | sub-ppb to ~3000 ppb, per compound |
| Jirovetz et al. 2002 | β-Caryophyllene | ~64 ppb |
| Lis-Balchin 2002 | Linalyl acetate, 1,8-cineole | ~10–12 ppb |
| Mann & Staba 1986 | α-Bisabolol | ~22 ppb |
| Buttery, Seifert, Guadagni & Ling 1969 | IBMP | ~2 ng/L water |
| Czerny et al. 2008 | 2-Ethyl-3,5-dimethylpyrazine, 2,3-diethyl-5-methylpyrazine, phenylacetaldehyde | ~0.001–4 ppb |
| Blank, Sen, Grosch 1992 | Furfurylthiol | ~0.005 ppb |
| Tominaga et al. 1998 | 3-Mercaptohexanol, 4MMP | ~0.8–60 ng/L |
| Mayer, Czerny, Grosch 2000 | Methanethiol | ~0.02 ppb |
| Schwab et al. 2008 | γ-Decalactone, γ-nonalactone | ~11–30 ppb |
| Pham et al. 1995 | Sotolon | ~0.3 ppb |
| Friedman 2017 | Cinnamaldehyde | ~1.1 ppb |
| Lermusieau, Noël, Liégeois & Collin 1999 | (E)-2-Nonenal | ~0.08 ppb |
| Bartowsky & Henschke 2004 | Diacetyl | ~5–15 ppb in beer |
| Sefton et al. 2011 | β-Damascenone | ~0.002 ppb |
| Maga 1978 | Guaiacol | ~3 ppb |
| Czerny & Grosch 2000 | 4-Vinylguaiacol | ~3 ppb |
| Ahmed, Dennison, Dougherty & Shibamoto 1978 | β-Ionone | ~0.007 ppb in water |
| Combet et al. 2006 | 1-Octen-3-ol | ~10 ppb |
| Buttery et al. 1995 | Furaneol (HDMF) | ~10 ppb |
| Darriet et al. 2000 | Geosmin | ~0.01 ppb in water |
| Lawrence 2007 | Menthol | ~50 ppb |
| Perry & Hayes 2016 | Methyl anthranilate | ~300 ppb |
| Larsen & Poll 1990 | Raspberry ketone | ~1-10 ppb |
| Jennings & Sevenants 1964 | Ethyl (E,Z)-2,4-decadienoate | Bartlett-pear character impact |
| Schieberle 1990 | (E,Z)-2,6-Nonadienal | ~0.01 ppb in water |
| Buttery, Ling, Juliano & Turnbaugh 1983 | 2-Acetyl-1-pyrroline | ~0.1 ppb in water |
| Pittet, Rittersbacher & Muralidhara 1970 | Maltol, ethyl maltol | caramel/cotton-candy; ethyl maltol roughly an order of magnitude stronger than maltol |
| Takeoka et al. 1995 | cis-3-Hexen-1-ol | ~70 ppb |
| Guth 1997 | 2-Phenylethanol | ~10 mg/L in wine |
| Ohloff 1994 | trans-Anethole | anise/fennel principal, 80-95% of oil |
| Curioni & Bosset 2002 | Butyric acid, isovaleric acid | cheese free-fatty-acid markers |
| Buser, Zanier & Tanner 1982 | TCA (2,4,6-trichloroanisole) | ~4 ng/L |
| Gunst & Verzele 1978 | MBT (3-methyl-2-butene-1-thiol) | ~4 ng/L in beer |
| Schieberle & Hofmann 1997 | Mesifurane (DMMF) | strawberry character-impact furanone |
| Klesk & Qian 2003 | Ethyl 2-methylbutanoate | ~1.5 µg/L (intense fruity ester) |
| Hatanaka 1993 | (E)-2-Hexenal | ~17 ppb green-leaf aldehyde |

### Note→compound linkage sources

Each backs one or more edges (which aroma a compound is claimed to drive). Listed
once per source, with the note links it supports.

| Source | Backs the link(s) |
|---|---|
| Acquaticci et al. 2024 | cookie butter → furfural |
| Dosoky et al. 2022 | root beer → methyl salicylate |
| Garvey et al. 2021 | white cake, yellow cake → furfural |
| Jin et al. 2018 | amaretto → benzaldehyde |
| Miranda et al. 2021 | moss → 1-octen-3-ol, hexanal |
| Poisson & Schieberle 2008 | Irish cream → vanillin, cis-whisky lactone, β-damascenone |
| Schlutt et al. 2007 | Irish cream, white chocolate → δ-decalactone |
| Shaw 1979 | citrus peel → limonene (lemon, orange, grapefruit) |
| Flament 2002 (*Coffee Flavor Chemistry*) | lemon→linalool; coffee/toast/burnt→furfural; caramel→furfural; yeasty→furfural |
| Klesk & Qian 2003 | berry → ethyl hexanoate (blackberry AEDA) |
| Sefton et al. 2011 | berry / stonefruit / apple / rose / violet / cherry / tobacco / honey / coffee → β-damascenone |
| Schwab et al. 2008 | stonefruit / cherry → γ-decalactone; berry → furaneol (strawberry) |
| Dimick & Hoskin 1983 | apple → ethyl butanoate |
| Salmon et al. 1996 | banana → isoamyl acetate / ethyl butanoate |
| Pino & Mesa 2006 | mango → myrcene / γ-decalactone / isoamyl acetate |
| Engel & Tressl 1991 | passionfruit → ethyl hexanoate / 3-MH(A) |
| Takahashi et al. 2013 | root beer, white chocolate, butterscotch, candy corn, white cake, yellow cake → vanillin |
| Tominaga et al. 1998 | grapefruit / passionfruit → 3-mercaptohexanol |
| Tominaga et al. 2000 | passionfruit → 4MMP |
| Ohloff 1994 (*Scent & Chemistry*) | rose→geraniol/linalool; clove/anise→eugenol; almond/cherry→benzaldehyde; pine→α-pinene/myrcene |
| Czerny et al. 1999 | jasmine→phenylacetaldehyde; coffee/toast→pyrazines; hazelnut→pyrazines; coffee→furaneol |
| Lis-Balchin 2002 | lavender→linalool/linalyl acetate; pine/lavender→1,8-cineole |
| Mann & Staba 1986 | chamomile→α-bisabolol/linalool |
| Ohloff 1994 | violet → β-ionone (violet principal odorant) |
| Klesk & Qian 2003 | berry → α-/β-ionone (blackberry) |
| Blank, Sen, Grosch 1992 | coffee / sulfury → furfurylthiol |
| Maga 1978 | smoky / burnt / tobacco → guaiacol |
| Czerny & Grosch 2000 | smoky → 4-vinylguaiacol |
| Tressl & Friese 1978 | clove → 4-vinylguaiacol |
| Jirovetz et al. 2002 | pepper / woody → β-caryophyllene |
| Mason, Johnson & Hamming 1966 | peanut → pyrazine |
| Buttery, Seifert, Guadagni & Ling 1969 | bell pepper → IBMP (threshold primary) & myrcene |
| Combet et al. 2006 | mushroom → 1-octen-3-ol / geosmin; mushroom→hexanal (partial overlap) |
| Darriet et al. 2000 | woody → geosmin |
| Lee & Noble 2003 | woody / vanilla → γ-nonalactone (oak lactones) |
| Ranadive 1992 | vanilla → vanillin |
| Serra Bonvehí & Ventura Coll 2003 | honey → phenylacetaldehyde |
| Counet et al. 2002 | chocolate → pyrazine / phenylacetaldehyde / furaneol |
| Pham et al. 1995 | caramel / maple → sotolon |
| Underwood & Filipic 1963 | maple → sotolon |
| Francis & Newton 2005 | winey → ethyl hexanoate / ethyl butanoate |
| Verstrepen et al. 2003 | yeasty → isoamyl acetate |
| Mayer, Czerny, Grosch 2000 | sulfury → methanethiol |
| Lermusieau, Noël, Liégeois & Collin 1999 | cardboard → (E)-2-nonenal |
| Berger 2007 | pineapple → ethyl butanoate / ethyl hexanoate / isoamyl acetate |
| Steingass, Carle & Schmarr 2015 | pineapple → ethyl butanoate |
| Pickenhagen et al. 1981 | pineapple → furaneol |
| Buttery et al. 1995 | caramel → furaneol |
| Friedman 2017 | cinnamon → cinnamaldehyde / benzaldehyde |
| Yao et al. 2021 | grape → hexanal, β-damascenone, (E)-2-hexenal |
| Zhu et al. 2021 | kelp / kombu → (E,Z)-2,6-nonadienal / 1-octen-3-ol |
| Gong et al. 2024 | kelp / kombu → hexanal |
| Shusterman & Avila 2003 | carbonation / sparkling water → carbonic acid (felt, not smelled) |
| Hatanaka 1993 | green → hexanal (green leaf volatiles) |
| Lawrence 2007 | mint → menthol / 1,8-cineole |
| Wang & De Luca 2005 | grape / concord → methyl anthranilate |
| Larsen & Poll 1990 | raspberry → raspberry ketone / β-ionone |
| Jennings & Sevenants 1964 | apple / pear → ethyl (E,Z)-2,4-decadienoate |
| Schieberle 1990 | melon / cucumber → (E,Z)-2,6-nonadienal / cis-3-hexen-1-ol |
| Schieberle 1991 | popcorn → 2-acetyl-1-pyrroline / 2-furfurylthiol / 4-vinylguaiacol |
| Schieberle & Grosch 1987 | fresh bread → 2-acetyl-1-pyrroline / (E)-2-nonenal, toast and wheat → 2-acetyl-1-pyrroline |
| Rohleder et al. 2019 | fresh bread → maltol |
| Pittet, Rittersbacher & Muralidhara 1970 | cotton candy / caramel → maltol / ethyl maltol |
| Ohloff 1994 | anise → trans-anethole |
| Serra Bonvehí & Ventura Coll 2003 | honey → 2-phenylethanol |
| Curioni & Bosset 2002 | cheesy / sweaty → butyric acid / isovaleric acid |
| Buser, Zanier & Tanner 1982 | musty / corked → TCA |
| Gunst & Verzele 1978 | skunky / lightstruck → MBT |
| Schieberle & Hofmann 1997 | strawberry → furaneol / mesifurane / ethyl 2-methylbutanoate / ethyl hexanoate |
| Horvat & Senter 1985 | blueberry → linalool / (E)-2-hexenal / geraniol |
| Klesk & Qian 2003 | blackberry → furaneol / ethyl hexanoate / α-/β-ionone / ethyl 2-methylbutanoate / linalool |
| Best et al. 2026 | brown butter → furaneol, diacetyl, 2-nonanone |
| Martín et al. 2017 | chipotle → guaiacol (smoked paprika, the closest study found) |
| Azcarate & Barringer 2010 | jalapeño → IBMP, (Z)-3-hexenal, (E)-2-hexenal, hexanal. Thai chili by analogy |
| Luning et al. 1994 | red and yellow bell pepper → (E)-2-hexenal, hexanal, (Z)-3-hexenal |
| Kim, Park & Cho 2022 | roasted bell pepper → pyrazines (measured in roasted red pepper seeds) |
| Murakami et al. 2019 | habanero → 6-methyl-(E)-4-heptenyl 3-methylbutanoate |
| Jørgensen et al. 2000 | elderflower → cis-rose oxide, linalool, β-damascenone |
| Perfumer's Apprentice 2025 | blue raspberry → raspberry ketone, ethyl butanoate, benzaldehyde, maltol |
| Perfumer's Apprentice list 15989 | blue raspberry → β-ionone, ethyl hexanoate, isoamyl acetate |
| Perfumer's Apprentice list 308394R | banana candy → eugenol, limonene, vanillin |
| Perfumer's Apprentice list 602462 | banana candy → 2-methylbutyl acetate |
| Perfumer's Apprentice sheet 308394R | banana candy → isoamyl acetate, isoamyl isovalerate |
| Steinhaus et al. 2009 | guava → 3-mercaptohexyl acetate, (Z)-3-hexenal, 3-MH, furaneol, ethyl butanoate |
| Höferl et al. 2014 | juniper berry → α-pinene, myrcene, limonene |
| Spillman, Sefton & Gawel 2004 | oak barrel → cis-oak lactone, vanillin, eugenol, furfural |
| Rizzo et al. 2022 | smoked hickory → guaiacol, syringol |
| Lewinsohn et al. 1998 | lemongrass → citral (geranial and neral) |
| Warsito, Palungan & Utomo 2017 | makrut lime → citronellal, linalool |
| Zhang, Abu-Abied et al. 2025 | basil → eugenol (Genovese), estragole (Thai) |
| Jesenko, Vidrih & Zlatić 2025 | Granny Smith → hexanal, hexyl 2-methylbutanoate |
| Chai et al. 2026 | pumpkin → methional, diacetyl |
| Li et al. 2022 | pumpkin → 2-acetyl-1-pyrroline |
| Sun et al. 2010 | black cherry → benzaldehyde, hexanal, (E)-2-hexenal |
| Zlatić et al. 2017 | tart cherry → benzaldehyde, (E)-2-hexenal |
| Andreu-Coll et al. 2020 | prickly pear → 2,6-nonadienal, 2-hexenal, limonene |
| Wu et al. 2022 | dragon fruit → hexanal |
| Jenie et al. 2024 | turmeric → ar-turmerone |
| Ramírez-Rodrigues et al. 2011 | hibiscus → 1-octen-3-ol, hexanal |
| Huang et al. 2025 | kiwi → hexanal, hexenal isomers |
| Fricke & Schieberle 2020 | milk chocolate → vanillin, butanoic acid, guaiacol |
| Seyfried & Granvogl 2019 | dark chocolate → vanillin, 3-methylbutanoic acid, acetic acid, linalool |
| Liu et al. 2015 | dark chocolate → pyrazines. Milk chocolate → lactones |
| Liu et al. 2022 | white peach → (E)-2-nonenal |
| Schmidberger & Schieberle 2017 | truffle → bis(methylthio)methane, methional, diacetyl |
| Marco et al. 2024 | truffle → dimethyl sulfide |
| Ho et al. 2017 | white vinegar, balsamic vinegar → acetic acid |
| Mu et al. 2025 | leather → hexanal (emissions, not an odor study) |
| Hoven et al. 2003 | rubber → acetic, butanoic and 3-methylbutanoic acids |
| Satrani et al. 2006 | cedar → (E)-α-atlantone, β-himachalene |
| Heuberger, Hongratanaworakit & Buchbauer 2006 | sandalwood → α-santalol |
| Song, Tahmasebi & Yu 2014 | tar → guaiacol |
| Timón et al. 2004 | bacon → pyrazines, furans |
| Zhou et al. 2020 | bacon → guaiacol, hexanal, furfural |
| Blank & Grosch 1991 | dill → dill ether, carvone |
| Zeller & Rychlik 2006 | fennel → anethole, fenchone, estragole |
| Tava 2001 | hay → coumarin |
| Harvey, Zahardis & Petrucci 2014 | cut grass → cis-3-hexenyl acetate, cis-3-hexenol |
| Saittagaroon, Kawakishi & Namiki 1984 | roasted coconut → δ-lactones, pyrazines |
| Xi et al. 2016 | apricot → β-ionone, γ-decalactone |
| Azanza, Juvik & Klein 1994 | sweet corn → dimethyl sulfide |
| Wang et al. 2020 | raisins → 2-pentylfuran |
| Wysocki et al. 1997 | acetone odor threshold in air |
| Cepeda-Vázquez et al. 2018 | white and yellow cake → furfural (sponge cake) |
| Cameleyre et al. 2020 | cis-whisky lactone odor threshold |

> **On the short-form linkage cites:** sources in the linkage table that are not
> in the verified-full-bibliography table above (e.g. Flament 2002, Ohloff 1994,
> Pino & Mesa 2006) are asserted only at `Author year` precision. They name real
> works the edges are seeded from; promoting one to the full `REFERENCES` catalog
> means verifying its journal/volume/pages first. See
> [Verification status](#verification-status-checked-2026-06-11) for the per-cite
> audit and the handful that need a fix.

---

## Verification status (checked 2026-06-11)

Every short-form citation (those not already in the verified-full-bibliography
table) was checked against the published literature. Verdicts below. Items marked
⚠️ or ✗ are the action list — the underlying *science* is sound in every case, but
the citation string needs a fix or confirmation before it should be treated as
canonical.

### ✓ Confirmed — real paper, author/year/topic all check out

Buettner & Schieberle 1999 · Buttery 1981 · Jirovetz et al. 2002 ·
Lis-Balchin 2002 · Mann & Staba 1986 · Pham et al. 1995 · Maga 1978 ·
Combet et al. 2006 · Buttery et al. 1995 · Darriet et al. 2000 · Lawrence 2007 ·
Flament 2002 · Ohloff 1994 · Dimick & Hoskin 1983 · Salmon et al. 1996 ·
Pino & Mesa 2006 · Engel & Tressl 1991 · Tominaga et al. 2000 · Lee & Noble 2003 ·
Ranadive 1992 · Counet et al. 2002 · Underwood & Filipic 1963 ·
Francis & Newton 2005 · Berger 2007 · Pickenhagen et al. 1981 ·
Buttery et al. 1969 · Tressl & Friese 1978 · Perry & Hayes 2016 ·
Larsen & Poll 1990 · Jennings & Sevenants 1964 · Schieberle 1990 ·
Buttery, Ling, Juliano & Turnbaugh 1983 · Pittet, Rittersbacher &
Muralidhara 1970 · Takeoka et al. 1995 · Guth 1997 · Curioni & Bosset 2002 ·
Buser, Zanier & Tanner 1982 · Gunst & Verzele 1978 · Wang & De Luca 2005 ·
Schieberle 1991 · Schieberle & Hofmann 1997 · Horvat & Senter 1985.

### ✗ Original cite couldn't be verified — replacement found (✓ applied to index.html 2026-06-11)

Each of these now has a real, verified source that fits the same claim. All
replacements below are **already applied** to `index.html`.

- **Allen, Lacey, Boyd 1991** (IBMP threshold / bell pepper) → **Buttery, R. G.,
  Seifert, R. M., Guadagni, D. G., & Ling, L. C. (1969). Characterization of some
  volatile constituents of bell peppers. *J. Agric. Food Chem., 17*(6),
  1322–1327.** The original string conflated a 1994 author set ("Boyd") with a
  1991 year; the canonical primary for the IBMP threshold is Buttery 1969, which
  the tool *already cites elsewhere* for the bell-pepper edge. One fix closes two
  flags. (Allen/Lacey 1991 is real too — it's the Sauvignon-blanc *wine
  occurrence* paper — but it isn't the threshold primary.)
- **Naef 2011** (β-ionone threshold ~0.007 ppb) → **Ahmed, E. M., Dennison,
  R. A., Dougherty, R. H., & Shibamoto, T. (1978). Flavor and odor thresholds in
  water of selected orange juice components. *J. Agric. Food Chem., 26*(1),
  187–191.** This is the standard primary for the 0.007 ppb (7 ng/L) β-ionone
  water threshold. (Confirm the exact value in-paper before locking.) The tool's
  separate *violet → β-ionone* **edge** (also previously "Naef 2011") was
  re-anchored to **Ohloff 1994** — its "Violet Odorants and Rose Ketones" chapter
  is the natural source for β-ionone as the violet principal odorant.
- **Jiang & Zhang 2010** (berry → ethyl hexanoate) → **Klesk, K., & Qian, M.
  (2003). Aroma extract dilution analysis of cv. Marion (*Rubus* spp. hyb) and cv.
  Evergreen (*R. laciniatus* L.) blackberries. *J. Agric. Food Chem., 51*(11),
  3436–3441.** Verified AEDA study; ethyl hexanoate is among the identified
  aroma-active blackberry esters.
- **Buttery et al. 1990** (peanut → pyrazine) → **Mason, M. E., Johnson, B., &
  Hamming, M. (1966). Flavor components of roasted peanuts. Some low molecular
  weight pyrazines and pyrrole. *J. Agric. Food Chem., 14*(5), 454–460.** The
  foundational paper attributing pyrazines to roasted-peanut flavor. *FYI:* the
  best modern study (Chetschik, Granvogl & Schieberle 2010, *JAFC* 58, 11018)
  actually argues alkylpyrazines are *not* the key peanut odorants — worth knowing
  if the editorial wants to soften that edge's weight, but Mason 1966 legitimately
  backs the link.

### ⚠️ Year/author drift — corrected citations below (✓ applied to index.html 2026-06-11)

- **Bonvehí 2005** → **Serra Bonvehí, J., & Ventura Coll, F. (2003). Flavour index
  and aroma profiles of fresh and processed honeys. *J. Sci. Food Agric., 83*,
  275–282.** (Year was off by two.)
- **Steingass 2017** → **Steingass, C. B., Carle, R., & Schmarr, H.-G. (2015).
  *Anal. Bioanal. Chem., 407*(9), 2591–2608** (pineapple aroma by GC×GC–MS). The
  group's pineapple work is 2015, not 2017.
- **Lermusieau & Collin 2003** → **Lermusieau, G., Noël, S., Liégeois, C., &
  Collin, S. (1999). Nonoxidative mechanism for development of *trans*-2-nonenal
  in beer. *J. Am. Soc. Brew. Chem., 57*(1), 29–33.** The canonical
  nonenal-staling paper; correct year is 1999.
- **Schreier 1984** (berry → β-ionone) → applied as **Klesk & Qian 2003** (the
  same blackberry AEDA used for the berry-ester edge). That paper explicitly names
  α- and β-ionone as important to 'Marion' blackberry aroma, so it cleanly backs
  this edge too. The exact 1984 Schreier paper could not be confirmed; this is a
  verified, scope-appropriate substitute.

### Title note (no change needed)

- **Ohloff 1994** is correctly dated, but its 1994 title is *Scent and Fragrances:
  The Fascination of Odors and Their Chemical Perspectives* (Springer). *Scent and
  Chemistry* is the **2011** successor volume (Ohloff, Pickenhagen & Kraft). The
  parenthetical short-title in the code (“Scent & Chemistry”) is mildly
  anachronistic; author/year are right.

### Attribution notes (paper is real, but pointed at the wrong thing)

- **Buttery et al. 1969** is cited for *bell pepper → myrcene (terpene
  contribution)*, but its landmark finding is **IBMP** in bell pepper. The edge is
  fine; consider also using it as the IBMP threshold primary (see the Allen item).

> None of the flagged items are fabrications — each names a real researcher and a
> real, well-trodden area of flavor chemistry. The issue is citation *precision*
> (wrong year, wrong co-author, or a reference that couldn't be located), which is
> exactly what the integrity rule exists to catch.

---

## Maintaining this file

- The source of truth is `index.html` — the `EDGES`, compound `thresholdSrc`
  strings, and the `REFERENCES` catalog. This file is a curated read-out of those.
- When you add or change an edge or a threshold, update the relevant table here.
- When you verify a short-form cite into a full reference, move it into the
  `REFERENCES` catalog in `index.html` *and* the verified table above.
- Never add a row here that isn't backed by a real paper. See the integrity rule.

### Second tasting list (checked 2026-12-19)

The citation details for this batch were confirmed on Crossref. What each source
supports was read from its abstract, not the full paper, with these limits:

- **Borrowed evidence.** Thai chili uses jalapeño data, chipotle uses smoked paprika,
  roasted bell pepper uses roasted pepper seeds, and golden raisin uses air-dried raisins.
- **Not odor studies.** The leather source measured emissions. The juniper, makrut lime,
  turmeric and cedar sources report oil composition.
- **Built from ingredients.** No study was found of root beer, amaretto, Irish cream, white
  chocolate, toffee, butterscotch, candy corn or cookie butter. Their links
  come from studies of their ingredients, and each note says so in the app. White and yellow
  cake use sponge cake, vanilla and butter studies.
- **Blue raspberry and banana candy** rest on commercial flavors from one company. The safety
  data sheets give ranges. The component lists are the seller's GC/MS approximations, and the
  seller says they are for education only and are not the maker's formula.
- **Moss** rests on one Amazonian species. Mosses vary, so treat the link as an example.
- **Grape** rests on Hutai-8, a table grape with both European and American parents.
- **The Misc drawer on the Map** holds aromas with no exact place. Its shaded areas are
  sketches, and they are left out of the pins and the downloads.
- **No compound linked:** prune, huckleberry, marshmallow root, hickory, macadamia and bitters.
- **Threshold tiers** for the new compounds are estimates, except cis-whisky lactone and acetone.
