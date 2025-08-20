# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a documentation repository focused on dendrobatid frogs (poison dart frogs). The project contains Markdown files organized in a hierarchical structure documenting various species, care information, and resources.

## Repository Structure

- `Dendrobatids/` - Main content directory
  - `Care/` - Care-related documentation (currently empty)
  - `Dendrobatidae/` - Taxonomic organization by family
    - `Dendrobatinae/` - Subfamily documentation
      - `Ranitomeya/` - Genus-specific species documentation
  - `Genus/` - Genus-level documentation (currently empty)
  - `Resources.md` - External links and references
  - `Species.md` - Hierarchical species list with wiki-style links

## Content Organization

The repository follows a taxonomic hierarchy:
- Family level: Dendrobatidae
- Subfamily level: Colostethinae, Dendrobatinae, Hyloxalinae
- Genus level: Ranitomeya, Dendrobates, Oophaga, etc.
- Species level: Individual species documentation

Species are documented using wiki-style double-bracket links (`[[Species name]]`) in the Species.md file, suggesting this may be intended for use with a wiki system or knowledge base platform.

## File Types and Conventions

- All content is in Markdown format (.md files)
- Species names follow scientific nomenclature
- Wiki-style linking format used for cross-references
- Taxonomic structure mirrors scientific classification

## Species Documentation Guidelines

### Creating Species Files

When creating new species documentation, follow these guidelines:

1. **Use the Template**: Reference `SPECIES_TEMPLATE.md` for standardized structure and sections
2. **File Location**: Place species files in appropriate taxonomic directories (e.g., `Dendrobatids/Dendrobatidae/Dendrobatinae/Ranitomeya/`)
3. **File Naming**: Use format `Genus species.md` (e.g., `Ranitomeya imitator.md`)
4. **Focus on Uniqueness**: Include ONLY species-specific information that distinguishes the species from other dendrobatids

### Content Standards

**What to INCLUDE:**
- Species-specific characteristics and behaviors
- Unique morphological features or color patterns
- Distinctive habitat requirements or distribution
- Notable breeding biology or parental care
- Specialized captive care requirements
- Conservation concerns specific to the species
- Proper citations for all factual claims

**What to EXCLUDE:**
- General dendrobatid information (basic care, standard behaviors)
- Common poison dart frog characteristics
- Standard taxonomic hierarchy above genus level
- Universal amphibian biology information

### Research and Citation Requirements

**Required Sources:**
- Original taxonomic description (primary source)
- AmphibiaWeb or similar databases for distribution
- Peer-reviewed studies for behavioral claims
- Commercial breeding sources for captive care
- IUCN or conservation assessments for status

**Citation Format:**
- Use markdown footnotes: `[^1]`, `[^2]`, etc.
- Include full references section at end of file
- Provide URLs for online sources when available
- Cite primary sources when possible

### Research Process

1. **Taxonomic History**: Search for original species description and taxonomic revisions
2. **Morphology**: Research size, sexual dimorphism, color patterns, unique features
3. **Distribution**: Use AmphibiaWeb, field guides, and taxonomic studies
4. **Behavior**: Look for peer-reviewed behavioral studies and field observations
5. **Breeding**: Research reproductive biology and parental care patterns
6. **Captive Care**: Check commercial breeder recommendations and hobbyist forums
7. **Conservation**: Review IUCN assessments and threat analyses

### File Structure Template

Each species file should follow this structure:
1. Header with scientific name and common name
2. Taxonomic information with citations
3. Species-specific unique section (varies by species)
4. Distribution and habitat
5. Unique behaviors (species-specific only)
6. Breeding biology (if distinctive)
7. Species-specific captive care
8. Conservation notes
9. References section with proper citations

## Development Notes

This appears to be a content/documentation repository rather than a software project. There are no build tools, package managers, or development dependencies. Content management would involve:
- Adding new species documentation as Markdown files using the species template
- Updating the Species.md hierarchy when adding new species
- Maintaining taxonomic accuracy in file organization
- Ensuring all species files follow citation standards and focus on species-specific information