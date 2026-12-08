# Workspace Agent Guidelines

## Markdown to PDF Conversion
Whenever asked to convert, print, or export a Markdown (`.md`) document to PDF:
- Use the local Markdown-to-PDF tool: `node e:/Learning2026/md2pdf/md2pdf.js <file.md>` or `powershell -ExecutionPolicy Bypass -File e:/Learning2026/Convert-MarkdownToPdf.ps1 -MarkdownFile <file.md>`.
- Follow the instructions in the [`markdown-to-pdf-converter`](file:///e:/Learning2026/.agents/skills/markdown-to-pdf-converter/SKILL.md) skill.
- The tool handles pre-rendering Mermaid vector diagrams, harmonizing typography (~13-14px standard), bounding to A4, and setting 8mm narrow margins.
