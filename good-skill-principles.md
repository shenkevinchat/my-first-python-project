# Good Skill Principles

## Core Formula

**Good Skill = Expert-Exclusive Knowledge − Knowledge AI Already Knows**

Never explain concepts the AI already understands (e.g., "what is a PDF", "how code review works"). Instead, compress expert-unique mental models, decision principles, and hard-won failure patterns into loadable Markdown.

---

## Six Evaluation Dimensions

### 1. Token Efficiency
- Every paragraph must justify its token cost
- Remove explanations of basic concepts (e.g., don't explain what Python is, what JSON means)
- No redundant steps the AI can infer from common knowledge
- **Red flag**: Skill content reads like a tutorial for beginners

### 2. Mental Model Transmission
- Teach AI *how experts think*, not just *what steps to follow*
- Transmit decision frameworks, taste/aesthetics, and judgment criteria
- **Good example**: Frontend design skill emphasizes "aesthetic direction and when to break rules" rather than "how to write CSS"
- **Bad example**: "Step 1: Open file. Step 2: Apply changes." (mechanical, no judgment)

### 3. Anti-Pattern (NEVER) List
- Explicitly state what must never be done
- These are often the most valuable lines—failures that took real pain to learn
- **Examples**:
  - NEVER use generic AI-sounding design patterns
  - NEVER skip OCR check for scanned PDFs
  - NEVER hard-code credentials in scripts
- A skill without a NEVER list is likely missing expert knowledge

### 4. Precise Trigger Mechanism
- The `description` in YAML frontmatter determines *when* the skill activates
- Must clearly define: applicable scenarios, input types, task boundaries
- **Good**: "This skill should be used when the user wants to process, convert, or extract content from PDF files"
- **Bad**: "A skill for PDFs" (too vague) or "Use this skill for document tasks" (too broad)

### 5. Freedom-to-Task Match
- **Creative/taste-driven tasks** (e.g., design, writing style) → High freedom: provide principles and direction, NOT rigid steps
- **Precision/brittle tasks** (e.g., file format processing, API calls) → Low freedom: provide exact scripts and error handling
- Mismatch leads to either over-constraining creativity or under-constraining error-prone operations

### 6. On-Demand Loading Design
- For complex skills with large reference docs: use explicit `MANDATORY` loading instructions
- Prevent AI from skipping critical documents or over-loading unnecessary context
- Structure large skills so SKILL.md stays lean (<5k words) while references handle depth

---

## Five Skill Archetypes

### Type 1: Minimal Mental Model
**Use when**: Task requires creativity, taste, or judgment  
**Structure**: Short SKILL.md with principles, NO reference files needed  
**Example**: Frontend design skill — transmits aesthetic direction, anti-patterns for generic AI design  
**Key**: Give direction, not procedures. Trust the AI to execute once it has the mental model.

### Type 2: Tool-Operation
**Use when**: Precise, brittle operations where mistakes are costly  
**Structure**: Low-freedom SKILL.md + mandatory-load reference files + scripts  
**Example**: DOCX/PDF processing skill — exact library usage, error traps, edge cases  
**Key**: Leave no ambiguity. Provide scripts where possible. Force-load references.

### Type 3: Process-Oriented
**Use when**: Multi-phase complex projects  
**Structure**: SKILL.md with phase checkpoints + reference guides per phase  
**Example**: MCP server build skill — phase 1: scaffold, phase 2: implement, phase 3: test & publish  
**Key**: Define clear phase gates. Each phase should have explicit completion criteria.

### Type 4: Philosophy + Execution
**Use when**: Task requires a distinctive approach or philosophy before execution  
**Structure**: SKILL.md opens with philosophy/principles, then execution guide  
**Example**: Creative writing or art generation skill — establishes aesthetic philosophy, then execution parameters  
**Key**: Philosophy section sets unique identity. Execution section operationalizes it.

### Type 5: Navigation/Routing
**Use when**: Task covers multiple distinct sub-scenarios  
**Structure**: SKILL.md as router → points to specific sub-guides in references  
**Example**: Internal communication skill — routes to "email template", "meeting notes", "PR announcement" guides  
**Key**: Keep SKILL.md as a clean decision tree. Details live in references.

---

## Good vs. Bad Skill Examples

### PDF Processing Skill

**Bad Version**:
```
This skill helps you work with PDF files.
Steps:
1. Install PyPDF2
2. Open the file
3. Extract text
4. Save results
```
*Problems*: Basic tutorial, no decision guidance, no error handling, no expert knowledge.

**Good Version**:
```
## Tool Selection Decision Tree
- Text-based PDF → pdfplumber (better table extraction)
- Scanned PDF → MANDATORY: run OCR check first (pytesseract)
- Protected PDF → check permissions before attempting extraction

## Critical Traps
- NEVER assume text-based without checking: `pdf.pages[0].extract_text()` returns empty string for scanned docs
- NEVER use PyPDF2 for complex tables — column detection breaks
- Unicode issues: always encode output as UTF-8, not system default

## Edge Cases
- Multi-column academic papers: use layout analysis mode
- PDF/A compliance: standard tools may corrupt structure
```
*Why good*: Decision tree for tool selection, explicit failure traps, expert edge cases.

### Frontend Design Skill

**Bad Version**:
```
For frontend design:
1. Choose a color palette
2. Set typography
3. Add spacing
4. Make it responsive
```
*Problems*: Generic steps any AI already knows, no taste transmission, no anti-patterns.

**Good Version**:
```
## Aesthetic Direction
Push toward: editorial boldness, unexpected color pairings, purposeful negative space
Avoid: safe/committee-approved design, symmetry for its own sake

## NEVER
- NEVER use Inter as the primary font (screams AI-generated)
- NEVER use rounded cards with drop shadows as default components
- NEVER default to blue-and-white color schemes
- NEVER center-align body text

## Decision Principles
- When unsure: go more opinionated, not less
- Typography hierarchy > color hierarchy
- One unexpected element per design makes it memorable
```
*Why good*: Transmits taste and aesthetic judgment, strong NEVER list, non-obvious principles.

---

## Quick Self-Check Before Writing a Skill

Before writing any skill content, answer:
1. What would an expert do here that AI wouldn't naturally do?
2. What are the top 3 mistakes beginners make in this domain?
3. What non-obvious decisions need to be made during execution?
4. What should NEVER be done (even if it seems reasonable)?
5. Is this task brittle (needs scripts) or creative (needs principles)?

If you can't answer these questions, the skill will likely be low-value.
