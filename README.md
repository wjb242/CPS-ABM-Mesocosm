# CPS-ABM-Mesocosm-Experiments

Abstract

  Field flooding and the subsequent dispersion of foodborne pathogens through soil is a major concern for preharvest produce safety. This study used mesocosms to evaluate the dispersal of produce-relevant pathogens (E. coli O157:H7, S. Javiana, and L. monocytogenes) and two attenuated surrogate strains (S. Typhimurium and E. coli O88:H25) across three produce-growing-relevant soil types (silt loam, clay loam, and sandy loam). Floodwater was inoculated at ~10⁶ CFU/mL and bacterial concentrations were measured at five distances (up to 44.5 cm) and two depths (surface 0–5 cm; subsurface 5–15 cm) post-flooding. Through this mesocosm flooding study, we found that (i) pathogen concentrations decreased dramatically over the length of the mesocosm, (ii) L. monocytogenes dispersed less than E. coli O157:H7 and S. Javiana, (iii) surrogate strains dispersed similarly to their pathogenic counterparts, and (iv) soil type was not a major predictor of pathogen dispersal. 

# Files
##meso_final.csv

The primary cleaned dataset used for all bacterial concentration analyses. Contains 330 rows and 10 columns:

Column: Description
date: Date of mesocosm trial

soil_type: Soil type used in trial (Arkport sandy loam, Eel silt loam, Hudson clay loam)

trial_number: Trial replicate number within a given soil type

sample_type: Sample layer — surf (0–5 cm depth), sub (5–15 cm depth), or flood (floodwater baseline)

sample_position: Numeric position identifier (1–5) corresponding to distance from reservoir

distance_cm: Distance from floodwater reservoir divider (cm); sampling positions at 3.80, 14.0, 24.1, 34.3, and 44.5 cm

organism: Bacterial strain identifier

conc: Bacterial concentration (CFU/g soil, or CFU/mL for floodwater samples)

GWC: Gravimetric water content of the soil sample (g water / g dry soil)

VWC: Volumetric water content of the soil sample (cm³ water / cm³ soil)



##gwc_vwc_08112026.xlsx

Soil moisture dataset used for the water content analysis. Contains one sheet (gwc_vwc) with 60 rows spanning all soil type and trial combinations, with the following columns:

Column:	Description
soil_type:	Soil type abbreviation (Eel, Hud, Ark)

trial_number:	Trial replicate number within a given soil type

sample_type:	Sample layer — surf (surface) or sub (subsurface)

sample_position:	Numeric position identifier (1–5) corresponding to distance from reservoir

gwc:	Gravimetric water content (g water / g dry soil)

vwc:	Volumetric water content (cm³ water / cm³ soil)



##meso_model_analysis_09082026.Rmd

R Markdown file containing all data cleaning, statistical analysis, and figure generation for the manuscript. Requires meso_final.csv and gwc_vwc_08112026.xlsx to be in the working directory. Key sections include:

Data preparation — constructs grouping variables (meso, meso_organism, sample), joins floodwater baseline concentrations, and calculates the log₁₀ fold-change response variable (Y = log₁₀(conc / conc_flood)) and mean-centered distance

Descriptive statistics — summary stats by organism, soil type, and position; counts of values below the lower limit of detection (LOD = 100 CFU/g)

Linear mixed-effects model (LME) — fits the primary model predicting Y from fixed effects of mean-centered distance, soil type, sample layer, and organism (plus two-way interactions), with random effects for mesocosm, bacterial strain within mesocosm, and sampling position

Surrogate vs. pathogen model — a separate LME comparing dispersal between surrogate and pathogenic strain pairs
GWC/VWC model — LME examining gravimetric and volumetric water content as a function of distance, sample layer, and soil type using gwc_vwc_08112026.xlsx

Post-hoc comparisons — estimated marginal means and pairwise contrasts via the emmeans package

