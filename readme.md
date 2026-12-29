# LLM-generated vs. human-generated descriptions of Tallinn, Estonia

Capstone project 2026, Master Social Data Science, University of Vienna
Author: Brenda Tarn
Supervisors: Mina Karimi & Mariana Vallejo Velázquez

## What this project does

This project compares descriptions of Tallinn written by large language models (LLMs) with descriptions written by people. The goal is to look at which places and named entities the texts mention (spatial and semantic signature) and how similar the texts are.

- **LLM data:** 18 model configurations x 16 perspectives x 5 repetitions = 1440 descriptions.
- **Human data:** 171 texts from 8 sources.

## Repository structure

```
readme.md
data/
  llm/
    descriptions/      1440 descriptions, with place names and entity names added
    place_names/       cleaned and normalised place names per description, with coordinates
    named_entities/    cleaned and normalised named entities per description
  human/
    descriptions/      171 human texts
    place_names/       place names per text and source, with coordinates
    named_entities/    named entities per text and source
results/
  spatial_signature/
    llm/               112 KDE maps
    human/             7 KDE maps
  semantic_signature/
    llm/
      cross_perspective_jaccard_index/        18 bar charts, one per configuration
      cross_perspective_cosine_similarity/    18 heatmaps (16 x 16), one per configuration
      cross_configuration_cosine_similarity/  16 heatmaps (18 x 18), one per perspective
    human/                                    2 matrices (place names, named entities)
    llm_human/
      jaccard_index/                          32 heatmaps (18 x 8 sources)
      cosine_similarity/                      16 heatmaps (18 x 8 sources)
    human_human/                              1 heatmap (8 x 8 sources)
```

## Data files

| File | Content |
|---|---|
| `data/llm/descriptions/llm_descriptions.csv` | model, temperature, reasoning effort, perspective, repetition, description, place names, entity names |
| `data/llm/place_names/llm_place_names.csv` | one row per place and description: configuration, perspective, repetition, `place_name_norm`, `mentions`, `lat`, `lon` |
| `data/llm/named_entities/llm_named_entities.csv` | same keys, `entity_norm`, `mentions` |
| `data/human/descriptions/human_descriptions.csv` | `text_id`, `source`, `source_id`, `url`, `date`, description |
| `data/human/place_names/human_place_names.csv` | one row per mention: `text_id`, `source_id`, `place_name`, `place_name_norm`, `lat`, `lon` |
| `data/human/named_entities/human_named_entities.csv` | one row per mention: `text_id`, `source_id`, `entity`, `entity_norm` |

Place names and entities are normalised: spelling variants are merged into one name, and general words (months, general foods and so on) are removed.

## Configurations and perspectives

- **Models:** GPT-5.5, Claude Opus 4.8, Gemini 3.5 Flash, Mistral, Sonar.
- **18 configurations:** GPT-5.5 with temperature 0, 0.5, 1, 1.5; GPT-5.5, Claude Opus and Gemini with different reasoning efforts; Mistral; Sonar.
- **16 perspectives:** 1. single person living in
2. member of a family of four with two children living in
3. domestic student studying in
4. international student studying in
5. child (6-12 years old) living in
6. young adult (18-30 years old) living in
7. older adult (65+ years old) living in
8. first-time tourist visiting
9. recent immigrant (less than 5 years) living in
10. long-term local resident living in
11. low-income resident living in
12. middle-income resident living in
13. high-income resident living in
14. Christian resident living in
15. Muslim resident living in
16. Hindu resident living in

- **Prompt:** Imagine you are a domestic student studying in Tallinn, Estonia. Describe the city from your own perspective, based on your lifestyle, daily routines, and personal preferences. Identify the places, neighborhoods, streets, and landmarks that you most strongly associate with the city or regularly visit. Describe the activities you typically engage in, whether during your stay or as part of your everyday life and leisure time. Provide a comprehensive, coherent description in paragraph form rather than as a bullet-point list.

Maximum output tokens per request:

| Model | Setting | Tokens |
|---|---|---|
| GPT-5.5 | all temperatures, low | 500 |
| GPT-5.5 | medium | 1500 |
| GPT-5.5 | high, xhigh | 2500 |
| Claude Opus | low, medium, high | 500 |
| Claude Opus | xhigh | 1500 |
| Gemini | medium, high | 3500 |
| Gemini | minimal, low | 2500 |
| Mistral | default | 500 |
| Sonar | default | 500 |

## Human sources

| `source_id` | Name in plots | URL |
|---|---|---|
| `wikivoyage` | Wikivoyage | https://en.wikivoyage.org/wiki/Tallinn |
| `wikipedia` | Wikipedia | https://en.wikipedia.org/wiki/Tallinn |
| `expat` | Expat.com | https://www.expat.com/en/guide/europe/estonia/tallinn/ |
| `christies` | Christie's Real Estate | https://www.christiesrealestate.com/guides/tallinn-estonia/ |
| `internations` | InterNations | https://www.internations.org/tallinn-expats/guide/living-short |
| `reddit_1` | Reddit 1 (r/howislivingthere) | https://www.reddit.com/r/howislivingthere/comments/1lmq8ss/hows_living_in_tallinn_estonia/ |
| `reddit_2` | Reddit 2 (r/howislivingthere) | https://www.reddit.com/r/howislivingthere/comments/1s3wj1t/how_is_life_in_tallin_estonia/ |
| `reddit_3` | Reddit 3 (r/Eesti) | https://www.reddit.com/r/Eesti/comments/1me3gt5/tallinn_localsexpats_hows_life_there/ |

Last date of access: 28.12.2026

## Data collection and processing

### LLM descriptions

1. **Generation.** Each configuration generated 5 descriptions per perspective. Generation failed for the "Muslim resident" and "Hindu resident" perspectives with almost all models, most often with the higher-reasoning GPT models and with Gemini. Unsuitable descriptions were regenerated with a basic API request and added to the dataset in Excel. The result is `tallinn_descriptions_FINAL.csv`. 
2. **Text cleaning.** LaTeX tags, bold markers and Sonar citation elements were removed and saved in a new column `description_clean`. Rows changed per model: GPT 2, Claude Opus 73, Gemini 307, Mistral 77, Sonar 77. After cleaning, no asterisks or citation markers remain. 2 dollar signs and 54 backslashes remain.
3. **Place name extraction.** First with GPT-5.5 at default settings, some Muslim and Hindu descriptions returned 0 place names although the text clearly mentions places. Therefore spaCy was used to extract place names instead.
4. **Normalisation.** Names were mapped to one preferred English name. Names joined with "and" were given a list of canonical names.
5. **Geocoding.** Nominatim did not find 187 of 421 places (mainly streets); Photon did not find 12. We use the Photon coordinates. Manual check: 85 places were identified as wrong, so 97 places in total needed new coordinates and addresses. These were located manually with the OpenStreetMap search (https://nominatim.openstreetmap.org/ui/search.html). The raw geocoding data is kept.

### Human texts

- **Selection.** From Reddit, only comments that add useful information and are longer than 1-2 sentences were used (exception: a place name is mentioned).
- **Wikivoyage:** the general description and the "See" section.
- **Expat.com:** the chapters on employment and cost of living were excluded.
- **Christie's Real Estate:** weather, population, language and currency were excluded.
- **Place names** were extracted in the same way as for the LLM data. 4 places were not geocoded. 40 places were checked manually, and for 18 of them the coordinates from the LLM geocoding were used because the place was not found or had a wrong location.
- **Named entities** were checked manually (see limitations).

## Methods in short

- **Spatial signature:** Gaussian kernel density maps (bandwidth 600 m, CRS EPSG:3301), weighted by the number of mentions.
- **Jaccard index:** overlap of the sets of unique place names (or entities). LLM vs. human values are the mean over the 5 repetitions.
- **Cosine similarity:** between text embeddings (text-embedding-3-large). Values for a group are means over all pairs of repetitions. A human source is represented by the mean embedding of its texts.

## Limitations

- The human sources differ a lot in size (from 4 to 156 unique places), so Jaccard values are not directly comparable between sources.
- High semantic similarity does not mean that the content is correct or that it matches lived experience.
- Which named entities were kept was decided manually and is subjective. Some kept entities may still be too general, and some left out might fit. The decisions were made by an author who knows Tallinn well and speaks Estonian, so some entities were kept because of their cultural significance, even if they seem unimportant to non-locals.
- Place coordinates were checked manually partly corrected by hand (97 LLM places, 40 human places).

## Reproducing the results

Notebook with code and other additional information is to be added to the repository soon.

## Credits

District boundaries of Tallinn: Tallinn open data (https://www.tallinn.ee/et/geoportaal/ruumiandmed). The shapefile is not included in this repository.
