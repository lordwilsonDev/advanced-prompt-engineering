# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository:** advanced-prompt-engineering
**Purpose:** A comprehensive resource for advanced prompt engineering techniques, patterns, and best practices
**Current State:** New repository - initial setup phase

This repository serves as a knowledge base and practical guide for advanced prompt engineering, including techniques for working with large language models, optimization strategies, and real-world application patterns.

---

## Repository Structure

```
advanced-prompt-engineering/
├── CLAUDE.md                 # This file - AI assistant guide
├── README.md                 # User-facing documentation
├── docs/                     # Documentation and guides
│   ├── techniques/           # Prompt engineering techniques
│   ├── patterns/             # Common prompt patterns
│   ├── case-studies/         # Real-world examples
│   └── best-practices/       # Guidelines and conventions
├── examples/                 # Example prompts and implementations
│   ├── basic/                # Foundational examples
│   ├── advanced/             # Complex use cases
│   └── templates/            # Reusable prompt templates
├── tools/                    # Utility scripts and tools
├── tests/                    # Test cases for prompts
└── assets/                   # Images, diagrams, etc.
```

---

## Development Workflow

### Branch Strategy

- **Main Branch:** `main` - Production-ready content
- **Development:** Feature branches following pattern `claude/descriptive-name-{session-id}`
- **Hotfixes:** For critical documentation fixes

### Commit Guidelines

1. **Clear, Descriptive Messages:**
   - Use imperative mood: "Add prompt chaining technique" not "Added..."
   - First line: 50 chars or less
   - Body: Explain what and why, not how

2. **Commit Types:**
   - `docs:` - Documentation changes
   - `feat:` - New examples or techniques
   - `fix:` - Corrections or clarifications
   - `refactor:` - Reorganization without content changes
   - `test:` - Adding or updating test cases

### Git Operations

- Always push to designated branch: `claude/claude-md-mibof6ue4ocim046-0189BXwWnm133nN3r9E4PPfN`
- Use: `git push -u origin <branch-name>`
- Retry network failures up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

---

## Content Standards

### Documentation Quality

1. **Clarity:** Write for both beginners and advanced users
2. **Examples:** Every technique should have practical examples
3. **Attribution:** Credit sources and original authors
4. **Accuracy:** Verify all technical claims
5. **Accessibility:** Use clear language, avoid jargon where possible

### Markdown Conventions

- Use ATX-style headers (`#` syntax)
- Code blocks: Always specify language for syntax highlighting
- Lists: Use `-` for unordered, `1.` for ordered
- Links: Use reference-style for repeated URLs
- Tables: Align columns for readability in source

### Code Examples

```markdown
### Example Format

**Technique:** [Name]
**Difficulty:** [Beginner/Intermediate/Advanced]
**Use Case:** [When to use this]

**Prompt:**
```
[Example prompt here]
```

**Expected Output:**
```
[Example output]
```

**Explanation:**
[Why this works and key principles]
```

---

## Key Conventions for AI Assistants

### 1. Research First

- **ALWAYS** read existing files before suggesting changes
- Use the Explore agent for understanding codebase structure
- Search for similar content before creating new files

### 2. Maintain Consistency

- Follow existing patterns in documentation structure
- Match the tone and style of existing content
- Preserve formatting conventions (spacing, headers, etc.)

### 3. Content Organization

- **One Concept Per File:** Keep documents focused
- **Hierarchical Structure:** Use folders to group related content
- **Cross-References:** Link to related techniques/patterns
- **Index Updates:** Update main README when adding content

### 4. Quality Checklist

Before committing:
- [ ] Content is accurate and well-researched
- [ ] Examples are tested and work as described
- [ ] Markdown is properly formatted
- [ ] Links are valid and accessible
- [ ] No spelling or grammar errors
- [ ] Follows repository conventions

### 5. File Creation Guidelines

**When to Create New Files:**
- New prompt technique or pattern
- New case study or example
- New section of documentation

**When to Edit Existing Files:**
- Clarifying existing content
- Adding examples to existing techniques
- Fixing errors or outdated information
- Improving explanations

### 6. Security and Ethics

- **No Harmful Prompts:** Don't include prompts for malicious purposes
- **Privacy:** Avoid including personal or sensitive information
- **Responsible AI:** Include warnings for potentially risky techniques
- **Academic Integrity:** Properly cite all sources

---

## Prompt Engineering Best Practices

### Techniques to Document

1. **Foundational:**
   - Zero-shot prompting
   - Few-shot learning
   - Chain-of-thought reasoning
   - Role prompting

2. **Advanced:**
   - Prompt chaining
   - Constitutional AI
   - Tree of thoughts
   - Self-consistency
   - Retrieval-augmented generation

3. **Optimization:**
   - Token efficiency
   - Context window management
   - Temperature and sampling strategies
   - Prompt compression

### Documentation Template

Each technique should include:

```markdown
# [Technique Name]

## Overview
Brief description (2-3 sentences)

## When to Use
- Use case 1
- Use case 2
- Use case 3

## How It Works
Detailed explanation of the mechanism

## Examples

### Basic Example
[Simple, clear example]

### Advanced Example
[Complex real-world scenario]

## Best Practices
- Tip 1
- Tip 2
- Tip 3

## Common Pitfalls
- Pitfall 1 and how to avoid it
- Pitfall 2 and how to avoid it

## Related Techniques
- [Link to related technique 1]
- [Link to related technique 2]

## References
- [Source 1]
- [Source 2]
```

---

## Testing and Validation

### Prompt Testing

1. **Reproducibility:** Examples should produce consistent results
2. **Model Versions:** Note which models examples were tested on
3. **Edge Cases:** Document limitations and failure modes
4. **Variations:** Show how small changes affect outputs

### Documentation Testing

- All links must be valid
- Code blocks must have proper syntax
- Examples must be runnable (where applicable)
- Cross-references must be accurate

---

## AI Assistant Workflow

### For New Content Requests

1. **Research:** Search for existing related content
2. **Plan:** Outline structure before writing
3. **Draft:** Create initial content
4. **Review:** Check against quality standards
5. **Integrate:** Ensure it fits with existing content
6. **Commit:** Use proper commit message format

### For Updates/Fixes

1. **Read:** Fully understand current content
2. **Identify:** Locate specific sections to change
3. **Preserve:** Maintain existing style and structure
4. **Test:** Verify examples still work
5. **Commit:** Describe what changed and why

### For Exploration Tasks

1. **Use Task Tool:** Leverage Explore agent for codebase questions
2. **Document Findings:** Share discovered patterns
3. **Suggest Structure:** Propose organization improvements
4. **Ask Questions:** Clarify ambiguous requirements

---

## Special Considerations

### Version Control

- This is a documentation-focused repository
- Content evolves as prompt engineering advances
- Maintain historical examples with version notes
- Deprecate outdated techniques with explanations

### Collaboration

- Multiple AI assistants may work on this repository
- Each should read CLAUDE.md before making changes
- Maintain consistency across sessions
- Build upon previous work rather than duplicating

### Content Evolution

As prompt engineering evolves:
- Archive outdated techniques (don't delete)
- Add notes about current best practices
- Update examples with newer model capabilities
- Maintain backward compatibility in documentation

---

## Quick Reference

### Common Tasks

**Create new technique documentation:**
```bash
# Create file in appropriate directory
# Follow documentation template
# Add entry to README index
# Commit with "docs: add [technique name]"
```

**Update existing content:**
```bash
# Read existing file first
# Make targeted changes
# Preserve formatting
# Commit with "docs: update [what changed]"
```

**Fix errors:**
```bash
# Identify and verify the error
# Make minimal necessary changes
# Commit with "fix: correct [what was wrong]"
```

### File Naming Conventions

- Use lowercase with hyphens: `chain-of-thought.md`
- Be descriptive: `prompt-compression-techniques.md` not `compression.md`
- Use consistent prefixes for related files
- Date case studies: `2025-01-chatbot-case-study.md`

### Content Headers

```markdown
# Main Title (H1) - Once per file
## Major Sections (H2)
### Subsections (H3)
#### Details (H4) - Use sparingly
```

---

## Resources for AI Assistants

### Internal Tools

- Use `Grep` for content search
- Use `Glob` for file pattern matching
- Use Task tool with Explore agent for structural questions
- Use Read tool before any edits

### External References

When adding content, consult:
- Academic papers on prompt engineering
- Official model documentation
- Community best practices
- Verified benchmarks and studies

---

## Maintenance Notes

**Last Updated:** 2025-11-23
**Current Phase:** Initial repository setup
**Next Steps:**
- Create README.md
- Establish initial directory structure
- Add foundational technique documentation
- Create example templates

---

## Contact and Contribution

This repository is designed for AI-assisted prompt engineering research and documentation. All contributions should maintain the high standards outlined in this guide and focus on advancing the field of prompt engineering through clear, accurate, and practical content.

**Remember:** Quality over quantity. One well-documented, tested technique is worth more than ten superficial examples.
