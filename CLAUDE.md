# CLAUDE.md - AI Assistant Guide to awesome-selfhosted-data

**Last Updated**: 2025-11-16
**Current Branch**: `claude/add-project-documentation-014SubCQtZWuW3PQuAGfL73t`

## Repository Synopsis

**awesome-selfhosted-data** is the curated data repository that powers the popular [awesome-selfhosted](https://awesome-selfhosted.net) project - a comprehensive list of Free and Open-Source Software (FOSS) network services and web applications that can be self-hosted on your own servers as alternatives to SaaS providers.

This is a **data-first repository**, not a code repository. It maintains structured metadata about self-hostable software projects in YAML format, which is then processed and exported to multiple public formats.

### Key Statistics (as of 2025-11-16)
- **1,270 software projects** catalogued
- **94 functional tags/categories** (e.g., Analytics, Blogging Platforms, DNS, Password Managers)
- **36 platforms** (programming languages and deployment technologies)
- **160+ FOSS licenses** + 45 non-free licenses tracked
- **2,626 commits** by top contributor (nodiscc)
- **License**: Creative Commons Attribution-ShareAlike 3.0

### Public Outputs
The data in this repository is exported to:
1. **HTML**: https://awesome-selfhosted.net (recommended, powered by Sphinx + Furo theme)
2. **Markdown**: https://github.com/awesome-selfhosted/awesome-selfhosted (legacy, single-page format)

---

## Repository Structure

```
awesome-selfhosted-data/
├── software/              # 1,270 YAML files - one per project
│   ├── adguard-home.yml
│   ├── bitwarden.yml
│   └── ... (alphabetically organized, kebab-case naming)
│
├── tags/                  # 94 category/feature tags
│   ├── blogging-platforms.yml
│   ├── dns.yml
│   ├── password-managers.yml
│   └── ...
│
├── platforms/             # 36 language/technology platforms
│   ├── python.yml
│   ├── nodejs.yml
│   ├── docker.yml
│   └── ...
│
├── .hecat/                # hecat data processor configuration
│   ├── conf.py           # Sphinx configuration for HTML export
│   ├── import.yml        # Import from original markdown list
│   ├── export-markdown.yml
│   ├── export-html.yml
│   ├── update-metadata.yml  # GitHub API metadata updates
│   ├── url-check.yml
│   └── awesome-lint.yml
│
├── markdown/              # Export templates
│   ├── header.md
│   ├── footer.md
│   └── non-free-header.md
│
├── licenses.yml           # Free/Open-Source licenses (SPDX preferred)
├── licenses-nonfree.yml   # Non-free/proprietary licenses
├── Makefile              # Build automation
├── CONTRIBUTING.md       # Detailed contribution guidelines
├── README.md
├── AUTHORS               # Contributors list
└── LICENSE               # CC-BY-SA 3.0
```

---

## Technology Stack

- **Data Format**: YAML (structured metadata)
- **Processing Tool**: [hecat](https://github.com/nodiscc/hecat) v1.4.0 (Python-based data processor)
- **Documentation Generator**: Sphinx + MyST-Parser + Furo theme
- **CI/CD**: GitHub Actions
- **Version Control**: Git
- **Languages**: Python 3 (tooling), YAML (data)

---

## Data Schema

### Software Entry (`software/*.yml`)

```yaml
# Required fields
name: AdGuard Home                    # Display name
website_url: https://...              # Official website
description: User-friendly ads & trackers blocking DNS server.
licenses:                             # SPDX identifiers preferred
  - GPL-3.0
tags:                                 # Functional categories
  - DNS

# Optional fields
platforms:                            # Languages/tech required
  - Docker
source_code_url: https://github.com/AdguardTeam/AdGuardHome
demo_url: https://demo.example.com
depends_3rdparty: false              # External dependencies?
archived: false                       # Project archived?

# Auto-populated by GitHub API
stargazers_count: 28446
updated_at: '2025-05-21'
```

### Tag/Category (`tags/*.yml`)

```yaml
name: Project Management
description: '[Project management](https://en.wikipedia.org/wiki/Project_management) is...'
related_tags:                         # Optional
  - Ticketing
  - Task management & To-do lists
external_links:                       # Optional
  - title: awesome-sysadmin/Code Review
    url: https://github.com/awesome-foss/awesome-sysadmin#code-review
redirect:                             # Optional - prevents software from using this tag
  - title: External List
    url: https://...
```

### Platform (`platforms/*.yml`)

```yaml
name: Java
description: "[Java](https://en.wikipedia.org/wiki/Java_(programming_language)) is a high-level..."
```

---

## Build Pipeline & Automation

### Manual Build Commands (via Makefile)

```bash
make install              # Install hecat in Python virtualenv
make import               # Import from original awesome-selfhosted markdown
make update_metadata      # Fetch GitHub stats (stars, last update, archived status)
make awesome_lint         # Validate data against quality guidelines
make export_markdown      # Generate single-page markdown
make export_html          # Generate HTML site with Sphinx
make url_check            # Check for dead links
make authors              # Update contributors list
make clean                # Remove generated files
```

### Automated GitHub Actions Workflows

1. **`build.yml`** (on push to master)
   - Exports to both markdown and HTML repositories
   - Deploys to public endpoints
   - Uses deploy keys for authentication

2. **`daily-update-metadata.yml`** (scheduled daily)
   - Updates GitHub stats (stars, last commit dates)
   - Auto-commits changes

3. **`check-dead-links.yml`** (scheduled)
   - Validates all URLs
   - Reports issues to GitHub Issues #1

4. **`check-unmaintained-projects.yml`** (scheduled)
   - Identifies projects with no activity for 6-12 months
   - Reports to GitHub Issues #1

5. **`pull-request.yml`** (on PRs)
   - Validates proposed changes
   - Runs linting and quality checks

### Data Flow

```
awesome-selfhosted-data (YAML source)
    ↓
hecat (data processor)
    ↓
    ├──→ export_markdown → awesome-selfhosted (GitHub repo)
    │                      ↓
    │                      Single-page README.md
    │
    └──→ export_html → awesome-selfhosted-html (GitHub repo)
                       ↓
                       Static HTML site → awesome-selfhosted.net
```

---

## Contribution Guidelines & Quality Standards

### Curation Rules (from CONTRIBUTING.md)

**Projects are REMOVED if:**
- No development activity for 6-12 months
- Software is non-working
- Unmaintained without active community
- Persistent serious security issues
- Dead links (checked automatically)

**Projects QUALIFY if:**
- First release >4 months old
- Self-hostable on your own infrastructure
- Free and Open-Source Software
- Working web/network service application

### What Does NOT Qualify

- Cloud-dependent software
- Desktop/mobile/CLI apps requiring separate sync server
- Libraries, SDKs, code-only projects
- PaaS/serverless platforms
- Generic container/deployment/virtualization tools
- Mere porting contributions (e.g., Dockerization alone)

### Description Writing Style

- **Concise**: "Minimalist text game" (not "A minimalist text game")
- **No redundancy**: Don't say "open-source", "free", "self-hosted" (implied)
- **Language note**: Add "(documentation in $LANGUAGE)" if not English
- **Alternatives**: Add "(alternative to $PRODUCT1, $PRODUCT2)" at end
- **Forks**: Add "(fork of $PROJECT)" at end
- **Static binaries**: Mention the programming language

### Naming Conventions

- **Files**: kebab-case (e.g., `my-awesome-software.yml`)
- **SPDX identifiers**: Preferred for licenses (e.g., `GPL-3.0`, `MIT`, `Apache-2.0`)

### Tag/Category Requirements

- Minimum **3 software projects** must reference a tag
- Use `Miscellaneous` tag for software not matching any category
- In single-page mode, software appears under first tag only

---

## What's Been Done

### Core Infrastructure ✅
- [x] Migrated from single markdown file to structured YAML data (1,270 projects)
- [x] Established comprehensive category taxonomy (94 tags)
- [x] Built automated export pipeline to markdown and HTML
- [x] Set up continuous integration with GitHub Actions
- [x] Implemented automated metadata updates from GitHub API
- [x] Created quality validation (awesome-lint)
- [x] Automated dead link checking
- [x] Automated unmaintained project detection

### Data Quality ✅
- [x] Documented contribution guidelines (CONTRIBUTING.md)
- [x] Established curation criteria
- [x] Implemented SPDX license identifiers
- [x] Added platform/technology tracking (36 platforms)
- [x] Created description writing style guide

### Recent Activity ✅
- Regular automated metadata updates (daily bot commits)
- Active curation removing unmaintained projects:
  - Gitblit (unmaintained since May 2024) - removed
  - turndown (unmaintained since May 2024) - removed
  - Ltsu, Jump, Releasebell - removed
  - Weblate demo link - updated
- New additions:
  - ByteStash - added
  - TriliumNext Notes - added (replacing unmaintained Trilium)
  - Statistics for Strava - added
- License updates (e.g., Directus)
- General cleanup of projects (P and Q categories)

---

## What's Worked Well

### Successful Patterns ✅

1. **Automation-First Approach**
   - Daily metadata updates keep GitHub stats fresh
   - Automated dead link detection prevents link rot
   - Automated unmaintained project detection maintains quality
   - Bot commits show consistent maintenance (most recent: 91eb9bc)

2. **Data-Driven Architecture**
   - Clean separation: data (YAML) → processing (hecat) → output (Markdown/HTML)
   - Single source of truth for 1,270+ projects
   - Easy to validate, lint, and transform

3. **Quality Curation**
   - Active removal of unmaintained software
   - Community-driven contributions via PRs
   - Clear guidelines reduce low-quality submissions

4. **Community Engagement**
   - Well-documented CONTRIBUTING.md
   - Issue templates for additions
   - Canned replies for common situations (e.g., "no tagged releases")

5. **Scalability**
   - From single markdown file to 1,270 individual YAML files
   - Automated processing handles large dataset
   - Multiple output formats from single source

---

## Challenges & What Hasn't Worked

### Ongoing Challenges ⚠️

1. **Maintenance Burden**
   - 1,270+ projects require constant monitoring
   - Manual review needed for unmaintained project removal
   - Community contributions require review and validation

2. **Data Quality Issues**
   - Inconsistent naming conventions (despite guidelines)
   - Dead links appear despite automated checks
   - Projects become unmaintained over time (natural churn)

3. **Scalability Concerns**
   - More projects = more maintenance overhead
   - Balancing comprehensiveness with quality
   - Tag proliferation (94 tags, risk of overlap/confusion)

4. **Community Education**
   - Contributors don't always follow kebab-case naming
   - Description style guide not always followed
   - Premature submissions (projects <4 months old)

5. **Technical Debt**
   - Dependency on hecat (external tool)
   - Force-push strategy for HTML export (see Makefile:69)
   - Multiple repositories to coordinate (data, markdown, HTML)

---

## What's Next To Do

### Immediate Priorities 🎯

1. **Continue Active Curation**
   - Monitor for unmaintained projects (6-12 month rule)
   - Review automated check results (Issues #1)
   - Remove dead links and non-working software

2. **Data Quality Improvements**
   - Validate all descriptions against style guide
   - Ensure consistent kebab-case naming
   - Audit tag usage (consolidate similar tags?)

3. **Automation Enhancements**
   - Improve unmaintained project detection
   - Add more quality checks (description length, grammar?)
   - Consider automated PR validation

### Medium-Term Goals 🚀

1. **Documentation**
   - ✅ Create CLAUDE.md (this file)
   - Improve tag descriptions (some are minimal)
   - Document platform requirements more clearly

2. **Community Growth**
   - Encourage more contributions
   - Better onboarding for new contributors
   - Consider contributor recognition

3. **Quality Standards**
   - Stricter enforcement of 4-month release age rule
   - Better fork differentiation requirements
   - Security issue tracking

### Long-Term Vision 🌟

1. **Enhanced Metadata**
   - Track security audits/certifications
   - Add installation difficulty ratings?
   - Resource requirements (CPU/RAM/disk)?

2. **Better Discovery**
   - Improve tag taxonomy (avoid overlap)
   - Add "related software" suggestions
   - Better platform filtering

3. **Sustainability**
   - Reduce maintenance burden through better automation
   - Consider community maintainer roles
   - Funding for domain costs (Liberapay exists)

---

## Common Operations for AI Assistants

### Adding New Software

1. Create `software/my-new-software.yml` (kebab-case naming)
2. Use template from `.github/ISSUE_TEMPLATE/addition.md`
3. Fill required fields: name, website_url, description, licenses, tags
4. Add optional fields: platforms, source_code_url, demo_url
5. Remove comments and unused fields
6. Commit: "add My New Software"
7. Create PR

### Removing Software

1. Find file: `software/project-name.yml`
2. Delete the file
3. Commit: "Remove Project Name (reason - e.g., unmaintained since DATE)"
4. Create PR

### Adding a Tag/Category

1. Create `tags/tag-name.yml` (kebab-case)
2. Ensure minimum 3 projects will reference it
3. Add name and description (markdown allowed)
4. Optionally add related_tags, external_links
5. Update relevant software/*.yml files to use new tag

### Adding a Platform

1. Create `platforms/platform-name.yml` (kebab-case)
2. Add name and description (with Wikipedia link if applicable)
3. Update relevant software/*.yml files to reference it

### Running Quality Checks

```bash
make install              # First time setup
make awesome_lint         # Validate data
make url_check            # Check for dead links
make update_metadata      # Refresh GitHub stats
```

### Exporting to Markdown/HTML

```bash
make export_markdown      # Generate markdown (local preview)
make export_html          # Generate HTML (local preview)
```

---

## File Locations Quick Reference

| What | Where |
|------|-------|
| Software projects | `software/*.yml` (1,270 files) |
| Categories/tags | `tags/*.yml` (94 files) |
| Platforms/languages | `platforms/*.yml` (36 files) |
| Free licenses | `licenses.yml` |
| Non-free licenses | `licenses-nonfree.yml` |
| Build configuration | `Makefile` |
| hecat configs | `.hecat/*.yml` |
| Contribution guide | `CONTRIBUTING.md` |
| CI workflows | `.github/workflows/*.yml` |
| Issue templates | `.github/ISSUE_TEMPLATE/*.md` |

---

## Important Context for AI Assistants

### When Working on This Repository

1. **Always use kebab-case** for new file names (e.g., `my-awesome-project.yml`)
2. **Validate before committing**: Run `make awesome_lint` if possible
3. **Follow description style**: Concise, no redundant terms, alternatives at end
4. **Check minimum ages**: Projects must be >4 months old
5. **SPDX identifiers**: Prefer standard license identifiers (GPL-3.0, MIT, Apache-2.0)
6. **Tag minimums**: New tags need ≥3 projects referencing them

### Current Branch Status
- **Active Branch**: `claude/add-project-documentation-014SubCQtZWuW3PQuAGfL73t`
- **Main Branch**: `master`
- **Clean Status**: No uncommitted changes

### Key People
- **Top Contributor**: nodiscc (2,626 commits)
- **Major Contributors**: n8225, Kickball, Kieran, Rabenherz112
- **Bot**: awesome-selfhosted-bot (automated commits)

---

## External Resources

- **HTML Site**: https://awesome-selfhosted.net
- **Markdown Version**: https://github.com/awesome-selfhosted/awesome-selfhosted
- **This Repository**: https://github.com/awesome-selfhosted/awesome-selfhosted-data
- **hecat Documentation**: https://github.com/nodiscc/hecat
- **Funding**: https://liberapay.com/awesome-selfhosted/
- **License**: https://creativecommons.org/licenses/by-sa/3.0/

---

## Notes for Future Sessions

### Things to Remember

- This is a **data repository**, not a code repository - focus on data quality
- Automation is key - the bot runs daily, workflows check quality continuously
- Curation > Growth - better to have 1,000 quality projects than 2,000 mediocre ones
- Community-driven - respect contribution guidelines and existing patterns
- Multiple outputs - changes here affect both markdown and HTML versions

### Recent Trends (2024-2025)

- Active removal of unmaintained projects (6-12 month rule enforced)
- Transition projects (e.g., Trilium → TriliumNext)
- License updates and corrections
- Gradual cleanup of older entries
- Consistent bot-driven metadata updates

### Watch Out For

- **Force-push to HTML repo**: The Makefile amends commits (line 68-69), be careful
- **Case sensitivity**: Filenames are kebab-case but display names preserve original case
- **Tag order matters**: In single-page markdown, only first tag is used for category
- **GitHub API rate limits**: Metadata updates may hit limits with 1,270 projects

---

**End of CLAUDE.md**

*This document is intended to help AI assistants (like Claude) quickly understand the awesome-selfhosted-data repository structure, purpose, conventions, and current state. Update this file when significant changes occur to project structure or processes.*
