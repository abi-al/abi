# Abi Project Folder Structure

This document describes the organization of the Abi language project repository. The structure ensures every major section of the Abi design is mapped to a dedicated documentation file for clarity, maintainability, and ease of contribution.

---

## Root Directory
```
abi/
├── Abi-Design.txt         # Complete language specification
├── Abi-roadmap.txt        # Development roadmap
├── Folder-Structure.md    # This folder structure documentation
├── LICENSE.md             # Open license for the project
├── README.md              # Project overview and quickstart
└── docs/                  # Main documentation directory
```

## docs/ Directory (Section Mapping)
```
docs/
├── introduction.md                # Project introduction, vision, and goals
├── getting-started.md             # Quickstart guide for new users
├── phonetics.md                   # 1. Phonetics
├── phonology.md                   # 2. Phonology
├── tones.md                       # 3. Tones
├── morphology.md                  # 4. Morphology
├── syntax.md                      # 5. Syntax
├── semantics.md                   # 6. Semantics
├── pragmatics.md                  # 7. Pragmatics
├── cefr-alignment.md              # 8. CEFR Alignment
├── ai-human-communication.md      # 9. AI-Human Communication
├── orthography.md                 # 10. Orthography & Writing System
├── lexicon.md                     # 11. Lexicon Development
├── sociolinguistics.md            # 12. Sociolinguistic Considerations
├── error-correction.md            # 13. Error Correction & Redundancy
├── technology.md                  # 14. Technology & Usability
├── acquisition.md                 # 15. Language Acquisition & Pedagogy
├── culture-pragmatics.md          # 16. Cultural & Pragmatic Functions
├── governance.md                  # 17. Standardization & Governance
├── corpus-data.md                 # 18. Corpus & Data Policy
├── testing-validation.md          # 19. Testing & Validation
├── interoperability.md            # 20. Interoperability
├── legal-ethics.md                # 21. Legal & Ethical Considerations
├── community-governance.md        # 22. Community Governance Details
├── documentation-tooling.md       # 23. Documentation & Tooling
├── migration-onboarding.md        # 24. Migration & Onboarding
├── sustainability-funding.md      # 25. Sustainability & Funding
│
├── curriculum/                    # CEFR-aligned learning modules and lesson plans
│   ├── A1.md
│   ├── A2.md
│   ├── B1.md
│   ├── B2.md
│   ├── C1.md
│   └── C2.md
│
├── list/                          # Word lists, frequency lists, and other lexical resources
│
├── researches/                        # Research papers, studies, and experimental reports
│
├── technology/                    # Digital tools, APIs, NLP, and AI integration
│   ├── keyboard-layouts.md
│   ├── unicode-support.md
│   └── nlp-integration.md
│
├── roadmap.md                     # Living roadmap and changelog
└── references.md                  # Bibliography and further reading
```

---

## Directory & File Purposes
- **Abi-Design.txt**: Full specification of Abi, including phonetics, grammar, tones, and more.
- **Abi-roadmap.txt**: Detailed roadmap with actionable development phases.
- **Folder-Structure.md**: This file, describing the project structure.
- **LICENSE.md**: Licensing and usage guidelines.
- **README.md**: Project introduction, summary, and links to core documents.
- **docs/**: Main documentation directory for guides, curriculum, and technical resources.
  - Each major section from Abi-Design.txt has a corresponding file for detailed documentation and expansion.
  - `curriculum/`: CEFR-aligned modules for structured language learning (A1–C2).
  - `list/`: Word lists, frequency lists, and other lexical resources.
  - `researches/`: Peer-reviewed research papers, experimental studies, and theoretical reports (e.g., Abi-Tone-System-Accessibility-Research-v0.1.0.md).
  - `technology/`: Integration guides for digital tools, APIs, NLP, and AI.
  - `roadmap.md`: Living roadmap and changelog.
  - `references.md`: Bibliography and further reading.

---

## Notes
- The `docs/` directory will be populated as the project develops.
- This structure supports clarity, maintainability, and ease of contribution for all collaborators.
