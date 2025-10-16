# MathTemplates — Code and Output Explanation

This project contains small static HTML templates that show individual math questions. Below I explain the common HTML structure used by the templates and what you will see in a browser when you open a file.

## Files

- `Template1_Q1.html`
- `Template1_Q2.html`
- `Template2_Q3.html`
- `Template2_Q4.html`

Each file is a standalone HTML document containing a single question (and optionally its answer or solution). The templates are intentionally simple so you can copy, edit, or integrate them into other tools.

## Common HTML structure (what to look for in each file)

Typical parts you'll find in each template:

- <!DOCTYPE html> and <html> tags: Defines the document type and root element.
- <head> section: Contains metadata like <meta charset="utf-8">, a <title>, and sometimes embedded CSS in a <style> block.
- <body> section: The visible page. Usually contains:
	- A header or question label, e.g. <h1> or <h2> with the question number.
	- The question text inside <p> or <div> tags. Mathematical expressions may be plain text, HTML entities, or using MathJax/KaTeX (if included).
	- Optional solution area, often marked with a class or comment so you can hide/show it.
	- Simple layout styles (margins, fonts) either inline or in the <style> block.

Example snippet (simplified):

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<title>Template1 Q1</title>
		<style>
			body { font-family: Arial, sans-serif; margin: 32px; }
			.solution { color: #2a7ae2; }
		</style>
	</head>
	<body>
		<h2>Question 1</h2>
		<p>Calculate the derivative of f(x) = x^2 + 3x.</p>
		<div class="solution">Solution: f'(x) = 2x + 3</div>
	</body>
</html>
```

## What you see when you open a template in a browser

- The browser renders the HTML: header, question text, and any inline-styled elements (solutions, hints).
- If MathJax or KaTeX is included in a template, you'll see properly formatted mathematical notation (fractions, integrals, superscripts). If not included, math may appear as plain text like x^2 or sqrt(2).
- Images or external assets will display only if the referenced files are present and the paths are correct (use an `assets/` folder and relative paths like `assets/image.png`).

## How to edit a template safely

1. Open the `.html` file with a text editor (VS Code, Notepad++, or plain Notepad).
2. Edit the question text inside the <p> or <div> tags. Save the file.
3. Reload the file in your browser to see changes.

If you want to add rendered LaTeX math, add a MathJax CDN script in the <head> (example available on request).




