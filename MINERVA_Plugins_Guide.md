# A Practical Guide to MINERVA Plugins and Tools

Babak Babaabasi · December 2026

## Contents

1. [What is a MINERVA plugin?](#part-1-what-is-a-minerva-plugin)
2. [Official plugins from the MINERVA team](#part-2-official-plugins-from-the-minerva-team-university-of-luxembourg-lcsb)
3. [Built-in MINERVA tool](#part-3-built-in-minerva-tool)
4. [AirPlugins](#part-4-airplugins-sbi-group-university-of-rostock-atlas-of-inflammation-resolution)
5. [Plugins from other groups](#part-5-plugins-from-other-groups)
6. [Related tools (not plugins)](#part-6-related-tools-not-plugins)
7. [Summary table](#part-7-summary-table)
8. [Further reading](#further-reading)

## Part 1. What is a MINERVA plugin?

MINERVA (Molecular Interaction NEtwoRk VisuAlization) is a web server for displaying, exploring and managing disease maps in the CellDesigner, SBML, SBGN and GPML formats. A **plugin** is a JavaScript file that adds a new capability to this environment: an analysis tool, a connection to an external database, or a new way of exploring the map. The plugin architecture was introduced in MINERVA version 12.

A plugin accesses the map data through a proxy object. It can read elements and annotations, highlight molecules and pathways, zoom in on part of the map, switch overlays on and off, and listen for events such as clicks. The MINERVA team's plugins are released under the open-source AGPL v3 license.

### How do you load a plugin?

- **Versions 12 to 17:** Click the Plugins icon at the top right. Plugins suggested by the server load with one click; for any other plugin, paste the address of its `.js` file into the URL box. The plugin panel opens on the right and is closed with Unload.
- **Version 18 and later (new interface):** Clicking the plugin icon opens two panels. Plugins registered by the server administrator are listed in the left panel, and users can also enter the address of their own plugin in the URL box.

### An important note about versions

Since version 18, MINERVA has had a completely new user interface, and the plugin API has changed as well. This is why there are separate starter kits: one for versions below 18, one for version 18 and above, and a newer one for version 22 and above. Most of the plugins in this guide were first written before version 18, but several official ones have since been updated (see [the section on version 21](#what-changed-in-version-21)). In version 20 (February 2026), the old interface was dropped entirely, access to DrugBank was removed, and OpenTargets replaced ChEMBL. Before using a plugin, check the server's version (usually shown at the bottom of the page or in the Info menu) and test the plugin on that same server.

### What changed in version 21?

[MINERVA 21.0.0](https://minerva.pages.uni.lu/release_notes/v21.0/21.0.0/) was released on 6 July 2026, and the last version 21 release is [21.0.7](https://minerva.pages.uni.lu/release_notes/v21.0/21.0.7/) (30 September 2026). These changes matter most for plugins:

- **Plugins per project:** A plugin can now be made default or available for an individual project.
- **More data for plugins:** The plugin API can now fetch all elements and all reactions, the logged-in user, and the MINERVA version.
- **MCP server:** MINERVA now includes an MCP (Model Context Protocol) server.
- **REST API:** There are new endpoints for generating a project's `config.json`, downloading a map with reaction IDs, and uploading and listing files. Fetching reactions is also faster.
- **Removed:** The old admin interface and support for Java 11 are gone. Projects can no longer be annotated during upload; a separate annotation endpoint does this instead.

The MINERVA team has also updated several official plugins. According to their changelogs and READMEs:

| Plugin | Works on version 21? | Supported versions |
| --- | --- | --- |
| [GSEA](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/gsea) | Yes | 21 and 22 (support for versions below 21 was dropped in 2.0.0) |
| [Stream export](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/streamexport) | Yes | 21 and 22 (support for versions below 21 was dropped in 3.0.0) |
| [Exploration](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/exploration) | Yes | 18 to 22 (support for versions below 18 was dropped in 2.0.0) |
| [Drug reactions](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/drug-reactions) | Yes | 18 to 22 (support for versions below 18 was dropped in 2.0.0) |
| [Starter kit 18](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/starter-kit-18) | Yes | 18 and above; for version 22 and above, use [starter kit 22](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/starter-kit-22) |
| [Disease variant associations](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/disease-associations) | Probably not | No update for the new interface found |
| [Guide](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/guide) | Probably not | Last updated for version 16.0 |

[Version 22](https://minerva.pages.uni.lu/release_notes/v22.0/22.0.0/) followed on 14 October 2026 and changed the plugin API again, so a plugin that works on version 21 should be tested again before it is used on version 22.

*In this guide, the "MINERVA version" box under each plugin shows which version it suits. Where no source states this explicitly, the entry is marked "inferred".*

## Part 2. Official plugins from the MINERVA team (University of Luxembourg, LCSB)

### 1. Disease variant associations

**What it does:** Finds the genes associated with a given disease and shows which of them are on the open map.

**How it works:** The user types the name of a disease. The plugin takes disease suggestions from the EFO ontology through the OLS service (EBI), finds the equivalent OMIM identifiers, and uses them to retrieve the associated genes and variants from the Proteins API (UniProt). These genes are then highlighted on the map.

**When to use it:** When you want to see which parts of the map contain the known genes of a disease, such as Alzheimer's disease or hypertension. It is a bridge between genetics and the mechanistic map.

**Plugin URL:** <https://minerva-dev.lcsb.uni.lu/plugins/disease-associations/plugin.js>

> **MINERVA version:** 12 to 17 (old user interface). It appears in the official plugin list of the version 17.1 manual. It was written with the old plugin API, so it probably will not load on version 18 or later.

### 2. Drug reactions

**What it does:** Shows the adverse reactions of drugs that act on molecules in the map.

**How it works:** It links an external data file of adverse drug reactions to the map elements. The user selects an adverse reaction, and the targets of the drugs that cause it are shown on the map.

**When to use it:** For examining drug safety at the level of mechanism: "Through which pathway on the map might this adverse reaction occur?"

**Plugin URL:** <https://minerva-service.lcsb.uni.lu/plugins/drug-reactions/plugin.js>

> **MINERVA version:** 18 to 22, for the current release (2.1.0). Support for versions below 18 was dropped in release 2.0.0. The older release is listed in the official manual for version 17.1.

### 3. Exploration

**What it does:** Explores the map around an "Entity of Interest" (EOI), regardless of where on the map or its submaps that molecule is drawn. It is very useful for molecules that appear several times in the network. With it, you can:

- see which submaps contain the EOI's interaction partners;
- see which cellular compartments these partners are in;
- explore step by step, from neighbors to neighbors of neighbors, within a given compartment;
- restrict the type of partners (for example, proteins only);
- highlight interactions on the map and locate each entity;
- trace the path of interactions back to the EOI, search by keyword, and export the state of the exploration.

**Plugin URL:** <https://minerva-service.lcsb.uni.lu/plugins/exploration/plugin.js>

> **MINERVA version:** 18 to 22, for the current release (2.1.0, October 2026). Support for versions below 18 was dropped in release 2.0.0 (April 2026). The older release is listed in the official manual for version 17.1.

### 4. GSEA (gene set enrichment analysis)

**What it does:** Calculates which pathways of the map are enriched for the elements of an overlay.

**How it works:** On maps that have defined pathway areas, it reads the active overlays (for example, your list of differentially expressed genes), runs an enrichment analysis, and highlights the significant pathways.

**When to use it:** After a transcriptome analysis: upload the differentially expressed genes (DEGs) as an overlay and see which subpathways of the map are most involved. A published example is the DEGs of GSE172188 on the rheumatoid arthritis fibroblast map (taken from the author's own slides).

**Plugin URL:** <https://minerva-service.lcsb.uni.lu/plugins/gsea/plugin.js>

> **MINERVA version:** 21 and 22, for the current release (2.0.0, October 2026). On older versions, the plugin only shows a message that the version is not supported. The older release is listed in the official manual for version 17.1. Requirement: the map must have defined pathway areas.

### 5. Guide

**What it does:** Opens a step-by-step guide, inside the page itself, that introduces the different parts of MINERVA.

**When to use it:** For teaching students or new users.

**Plugin URL:** <https://minerva-dev.lcsb.uni.lu/plugins/guide/plugin.js>

> **MINERVA version:** 12 to 17 (old user interface). It appears in the official plugin list of the version 17.1 manual. It was written with the old plugin API, so it probably will not load on version 18 or later.

### 6. Annotations linker

**What it does:** Opens custom HTML links in which a placeholder is filled with text from the annotation of the selected element.

**When to use it:** For example, you define a link template for GeneCards or GTEx, and clicking on any gene opens the page for that gene.

**Plugin URL:** <https://minerva-dev.lcsb.uni.lu/plugins/annotations-linker/plugin.js>

> **MINERVA version:** Old interface (before 18); hosted on the LCSB development server. The documentation does not state the exact version (inferred from where and when it was released).

### 7. Auto-login

**What it does:** Logs a specific user in to MINERVA automatically.

**When to use it:** In workshops and demonstrations, or when the private overlays of an account need to be viewed without any hassle.

**Plugin URL:** <https://minerva-dev.lcsb.uni.lu/plugins/auto-login/plugin.js>

> **MINERVA version:** Old interface (before 18). The documentation does not state the exact version (inferred).

### 8. Starter kit (for older versions)

**What it does:** A sample plugin that shows how a plugin interacts with MINERVA: reading elements, highlighting them, and listening for events. It is the starting point for writing your own plugin.

**How it works:** The plugin is a JavaScript file with a registration function. MINERVA calls this function when the plugin loads and passes it a proxy object, through which the plugin accesses the map data. It is built with npm, and the resulting `dist/plugin.js` file is published on GitHub.

**Plugin URL:** <https://raw.githubusercontent.com/davidhoksza/minerva-plugins-starter-kit/master/dist/plugin.js>

> **MINERVA version:** Versions below 18.0.0 (according to the repository's own description).

### 9. Starter kit 18 (for newer versions)

**What it does:** Plays the same role as the starter kit above, but for the new MINERVA user interface. If you want to write a new plugin for versions 18 to 21, this is the one to start from.

**Repository:** <https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/starter-kit-18>

> **MINERVA version:** Version 18 and above (according to the repository's own description). For version 22 and above, there is a newer [starter kit 22](https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/starter-kit-22). The old repository has been archived and moved to GitLab.com.

## Part 3. Built-in MINERVA tool

### 10. MolArt (3D protein structure viewer)

**What it does:** For each protein on the map, it shows the sequence, the sequence annotations (domains, sites, variants) and the experimental or predicted 3D structure side by side.

**How it works:** Right-click a protein node and choose its UniProt ID from the menu. MolArt is built on ProtVista (sequence display) and LiteMol (structure display). It is not a separate plugin and does not need to be loaded.

**When to use it:** When you want to see which protein domain a variant (for example, one from WES) falls in, and where it sits in the 3D structure.

> **MINERVA version:** Documented under the right-click menu in the manuals for versions 12 to 17. It is available only for proteins that have a UniProt ID. Whether it is present in version 18 and later needs to be checked on the server.

## Part 4. AirPlugins (SBI group, University of Rostock, Atlas of Inflammation Resolution)

Matti Hoch and colleagues built this collection for the AIR map. Its scientific basis is the "two-dimensional enrichment analysis" (2DEA) method, which combines network topology parameters with the fold changes caused by a molecular perturbation to infer downstream elements (phenotypes) and upstream elements (regulators).

An important point: AirXplore and AirOmics do not read their data from the MINERVA project itself, but from two public files, `Elements.json` and `Interactions.json`. To use them on another map, these files have to be generated for that map (with help from the AIR team), and the `URL_PLUGINFILES` and `URL_DATAFILES` variables in `AirPlugins.js` have to be changed.

### 11. AirXplore (exploration without data)

**What it does:** Explores the map without needing any user data. When you select an element, you see these tabs:

- **Regulations:** All elements that directly affect the selected element, with the type of interaction and PubMed references. The list can be filtered (for example, microRNAs only).
- **Targets:** All elements that the selected element directly affects.
- **Phenotypes:** The phenotypes it regulates directly or indirectly, with the type of regulation and the shortest path distance.
- **HPO:** A link to the Human Phenotype Ontology for related phenotypes and diseases.
- **Sequence:** Protein sequence information.
- **In silico perturbation:** You select elements and give them a log2FC of your choice or a knock-out. You then see the predicted level of every phenotype (between -1 and +1), with its p-value and "saturation" (the weighted percentage of its regulators that have changed).
- **Upstream enrichment:** The reverse of the previous tab. You enter changes in phenotypes, and the plugin finds the regulators that could be causing them.
- Interaction search, data export, and display of network topology features.

**Plugin page:** <https://air.bio.informatik.uni-rostock.de/plugins>

> **MINERVA version:** Written with the old plugin API (before 18) (inferred from the 2022 release date and the code structure).

### 12. AirOmics (omics data analysis)

**What it does:** Loads the user's omics data files (transcriptome, proteome and so on), estimates phenotype levels in each sample, and predicts the key regulators.

**When to use it:** In a published example, two RNA-seq datasets were analyzed on AIR to find the enriched downstream processes and upstream transcription factors.

> **MINERVA version:** Old API (before 18); inferred.

### 13. AirVariant (planned)

**What it does:** Maps genomic variant data and predicts the effect of variants on the map. According to the AIR page, it will be added in the future.

> **MINERVA version:** Not released yet.

### 14. Overlays (batch overlay creation)

**What it does:** Creates, displays or removes several overlays at once from uploaded files. It works on all MINERVA projects.

**When to use it:** When you have several DEG comparisons or several samples and do not want to create the overlays one by one.

**Plugin URL:** <https://raw.githubusercontent.com/sbi-rostock/AIR/master/PlugIns/Overlays.js>

> **MINERVA version:** Old API (before 18); inferred.

### 15. UserAccount

**What it does:** Lets users edit their own MINERVA profile information.

**Plugin URL:** <https://raw.githubusercontent.com/sbi-rostock/AIR/master/PlugIns/UserDetails.js>

> **MINERVA version:** Old API (before 18); inferred.

### 16. Centrality (network centrality)

**What it does:** Calculates network topology measures (node centralities) for all interactions or for a specific submap.

**When to use it:** For finding hub and bottleneck nodes in the map, which are good candidates for modeling or as drug targets.

**Plugin URL:** <https://raw.githubusercontent.com/sbi-rostock/AIR/master/PlugIns/Centrality.js>

> **MINERVA version:** Old API (before 18); inferred.

## Part 5. Plugins from other groups

### 17. CandActBase plugin (mapping a compound database)

**What it does:** Connects a disease map to a database of candidate therapeutic compounds. It was developed by Vinhoven and colleagues (Göttingen, 2021). It offers:

- display of all targets of all compounds in the database on the map;
- search by compound, which highlights the targets of a particular drug;
- reverse search: which compounds act on a given protein on the map? (MINERVA's own drug search did not offer this.)

**When to use it:** For drug repurposing. The use case in the paper is the CFTR life cycle map and the CandActCFTR database in cystic fibrosis. The code is openly available on GitLab.

> **MINERVA version:** Built with the old starter kit, so it suits versions before 18.

### 18. Stream export (upstream and downstream export)

**What it does:** Extracts and exports the part of the network that lies upstream and downstream of a node.

**When to use it:** For building a small, question-driven subnetwork from a large map, for example before converting it to a Boolean model.

**Plugin URL:** <https://minerva-service.lcsb.uni.lu/plugins/streamexport/plugin.js>

**Repository:** <https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/plugins/streamexport> (maintained by the MINERVA team)

> **MINERVA version:** 21 and 22, for the current release (3.0.0, October 2026). Older versions show a message instead of loading the plugin.

## Part 6. Related tools (not plugins)

### 19. automap (automated map construction)

**What it does:** An automated workflow from the MINERVA team for building a map of the molecular mechanisms of a disease. It searches for gene-disease and variant-disease associations, calculates the enrichment of existing maps and pathways, and combines the enriched diagrams with text mining data into a single map for MINERVA.

**Website:** <https://automap.elixir-luxembourg.org>

**Article:** Visualization of automatically combined disease maps and pathway diagrams for rare diseases

**Repository:** <https://gitlab.com/uniluxembourg/lcsb/BioCore/minerva/automap>

> **MINERVA version:** A standalone tool whose output is meant to be uploaded to MINERVA. The sources do not mention a dependency on a particular version.

### 20. MINERVA Net (global registry of maps)

**What it does:** A repository in which public MINERVA servers and maps register minimal information about themselves, and which provides a REST API access point for each map. It makes it possible to compare mechanisms across diseases.

**Website:** <https://minerva-net.lcsb.uni.lu/table.html>

> **MINERVA version:** A standalone service; any registered MINERVA server is visible in it.

### 21. PathRover (the author's own tools)

**What it does:**

- **minerva-detail-explorer:** Takes the address of any MINERVA server and shows the project, its submaps and the elements of each submap (identifier, name, type, references), with Excel export.
- **minerva-entity-explorer:** A reverse search engine. It takes the name of a gene or substance and tells you which maps and submaps contain it.

**Website:** <https://pathrover.ir>

> **MINERVA version:** These tools work from outside MINERVA through its REST API, not as plugins. The endpoints they use respond on at least versions 16 to 20.1.

## Part 7. Summary table

| Plugin / tool | Main function | MINERVA version |
| --- | --- | --- |
| Disease variant associations | Disease-associated genes on the map | 12–17 |
| Drug reactions | Adverse drug reactions on map targets | 18–22 |
| Exploration | Exploring the neighborhood of a molecule | 18–22 |
| GSEA | Pathway enrichment for an overlay | 21–22 |
| Guide | Step-by-step guide | 12–17 |
| Annotations linker | Custom links from annotations | Before 18 (inferred) |
| Auto-login | Automatic user login | Before 18 (inferred) |
| Starter kit | Template for writing a plugin | Below 18 |
| Starter kit 18 | Template for writing a plugin | 18 and above (22+: starter kit 22) |
| MolArt | Protein sequence and 3D structure | Built in; documented for 12–17 |
| AirXplore | Regulators, phenotypes, perturbation | Before 18 (inferred) |
| AirOmics | User omics data → phenotypes and regulators | Before 18 (inferred) |
| AirVariant | Variant mapping | Not released |
| Overlays | Creating several overlays at once | Before 18 (inferred) |
| UserAccount | Profile editing | Before 18 (inferred) |
| Centrality | Topology measures | Before 18 (inferred) |
| CandActBase plugin | Connecting the map to a compound database | Before 18 |
| Stream export | Exporting an upstream/downstream subnetwork | 21–22 |
| automap | Automated map construction | Standalone tool |
| MINERVA Net | Registry of servers and maps | Standalone service |
| PathRover | External exploration and search through the API | API of versions 16 to 20.1 |

## Further reading

1. Hoksza D. et al. (2019) MINERVA API and plugins: opening molecular network analysis and visualization to the community. *Bioinformatics* 35(21).
2. Gawron P. et al. (2016) MINERVA—a platform for visualization and curation of molecular interaction networks. *npj Syst Biol Appl*.
3. Hoch M. et al. (2022) Network- and enrichment-based inference of phenotypes and targets from large-scale disease maps. *npj Syst Biol Appl* 8. [doi:10.1038/s41540-022-00222-z](https://doi.org/10.1038/s41540-022-00222-z)
4. Hoch M. AirPlugins – Plugin User Guide.
5. Vinhoven L. et al. (2021) Mapping Compound Databases to Disease Maps—A MINERVA Plugin for CandActBase. *J Pers Med* 11:1072.
6. Gawron P. et al. (2023) Exploration and comparison of molecular mechanisms across diseases using MINERVA Net. *Protein Science*.
7. MINERVA documentation: <https://minerva.pages.uni.lu/> (manuals, release notes)
8. AIR plugins page: <https://air.bio.informatik.uni-rostock.de/plugins>
