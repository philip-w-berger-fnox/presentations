# Fortnox Marp Theme

A custom Marp theme matching Fortnox corporate branding, optimized for technical presentations with math notation.

## Quick Start

### 1. Install Marp CLI

```bash
npm install -g @marp-team/marp-cli
```

### 2. Build Your Presentation

```bash
# HTML (interactive, best for presenting)
marp --theme fortnox-theme.css sample-presentation.md -o presentation.html

# PDF (for sharing)
marp --theme fortnox-theme.css sample-presentation.md -o presentation.pdf

# PowerPoint (if you need .pptx)
marp --theme fortnox-theme.css sample-presentation.md -o presentation.pptx
```

### 3. Live Preview (recommended during editing)

```bash
marp --theme fortnox-theme.css -w sample-presentation.md
```

This opens a browser with live reload as you edit.

## VS Code Integration

Install the **Marp for VS Code** extension for the best editing experience:

1. Install extension: `ext install marp-team.marp-vscode`
2. Add to your workspace `.vscode/settings.json`:
   ```json
   {
     "markdown.marp.themes": ["./fortnox-theme.css"],
     "markdown.marp.enableHtml": true
   }
   ```
3. Preview slides directly in VS Code with Ctrl/Cmd + Shift + V

## Slide Syntax

### Basic Structure

Every Marp presentation starts with a YAML frontmatter:

```markdown
---
marp: true
theme: fortnox
math: katex
paginate: true
footer: 'Fortnox'
---
```

### Slide Separators

Use `---` to separate slides:

```markdown
# First Slide

Content here

---

# Second Slide

More content
```

### Title Slides

Add `<!-- _class: lead -->` before the slide content:

```markdown
<!-- _class: lead -->

# Main Title
## Subtitle
```

### Math Notation

Inline math: `$E = mc^2$`

Display math:
```markdown
$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

### Bullet Points

```markdown
- First point
- Second point
  - Nested point
- Third point
```

### Code Blocks

````markdown
```python
def hello():
    return "world"
```
````

### Images

```markdown
![width:400px](image.png)
```

### Two-Column Layout

```markdown
<!-- _class: columns -->

# Two Columns

<div>

Left column content

</div>

<div>

Right column content

</div>
```

## AI-Friendly Workflow

Marp is excellent for AI-assisted slide creation because:

1. **Plain text format** - Just markdown, easy to generate and edit
2. **Declarative** - Describe what you want, not how to build it
3. **Math support** - KaTeX/LaTeX notation works out of the box

### Prompting Tips for AI

When asking AI to create slides:

```
Create a Marp presentation about [topic]. 
Use the fortnox theme with:
- <!-- _class: lead --> for title slides
- KaTeX math notation for equations
- Bullet points for key concepts
- Code blocks where relevant

Structure: title slide, 4-6 content slides, closing slide.
```

### Example Prompt

> Create a Marp presentation explaining the Central Limit Theorem. 
> Include the mathematical formulation, a visual intuition slide,
> and a Python code example showing simulation.

## Theme Customization

### Colors (in fortnox-theme.css)

```css
:root {
  --fortnox-dark-green: #003825;    /* Title slide background */
  --fortnox-bar-green: #027534;     /* Bars, bullets */
  --fortnox-yellow: #ffc300;        /* Middle bar accent */
  --fortnox-bright-green: #05db34;  /* Right bar accent */
}
```

### Fonts

The theme uses Exo 2 from Google Fonts. To use a local font, modify the `@import` at the top of the CSS.

### Slide Dimensions

Default is 16:9 (1280×720). To change:

```yaml
---
marp: true
size: 4:3
---
```

## File Organization

Recommended structure:
```
my-presentation/
├── fortnox-theme.css
├── slides.md
├── images/
│   ├── diagram1.png
│   └── diagram2.png
└── output/
    ├── slides.html
    └── slides.pdf
```

## Troubleshooting

### Math not rendering
- Ensure `math: katex` is in the frontmatter
- Check KaTeX syntax (use `\` for commands, not `/`)

### Theme not loading
- Use full path: `marp --theme ./fortnox-theme.css`
- In VS Code, check `markdown.marp.themes` setting

### PDF export issues
- Install Chrome/Chromium for PDF generation
- Use `--allow-local-files` if images don't appear

### Fonts not loading
- Ensure internet connection for Google Fonts
- Or embed fonts locally in the CSS

## Resources

- [Marp Documentation](https://marpit.marp.app/)
- [Marp CLI](https://github.com/marp-team/marp-cli)
- [KaTeX Supported Functions](https://katex.org/docs/supported.html)
- [Marp VS Code Extension](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)