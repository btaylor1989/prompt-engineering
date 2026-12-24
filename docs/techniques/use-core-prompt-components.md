# Use the Core Prompt Components

Use the following four core prompt components to create an explicit, well-defined prompt.

**Prompt = [Action/Task] + [Constraints] + [Context] + [Output Format]**

1. Action/Task: Clearly state what you want the AI model to do.

   Examples:
   - "Write an email"
   - "Analyze a document"
   - "Summarize a PowerPoint slide deck"

2. Constraints: explicitly define what the response should include.

   Examples:

   - "Write 3 to 5 paragraphs"
   - "Use a standard professional tone"
  
3. Context: Provide relevant background information that the model must incorporate.
   Examples:
   - “This document is intended for experienced full-stack engineers”
   - “Include clear installation instructions”
4. Output format: Define how you want the output to be presented.
	 Examples:
   - “Include descriptive headings for each section”
   - “Format the document using Markdown”

The following example prompt contains each of these four core prompt components.
 
“Act as a senior technical writer and analyze the provided document to identify areas for improvement. Evaluate the document for clarity, usability, structure, and customer readiness, and suggest specific enhancements that would improve its effectiveness for end users.

Limit your response to 2–3 distinct, actionable recommendations, ensuring each suggestion is concise, relevant, and avoids redundancy.

The document is intended for external customers using a technical product (for example, an SDK or SoC).

Present your recommendations as a numbered list, with each item including a brief rationale."

[← Previous](main/docs/techniques.md) | [Next: Use Examples →](use-examples.md)

[Home](main/docs/index.md)
