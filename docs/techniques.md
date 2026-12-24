# Techniques

The following sections describe the techniques for building successful prompts.

- Learn the [core prompt components](#use-core-prompt-components) that comprise a good prompt.
- See [examples](techniques/use-examples.md) of well-engineered prompts that use the [core prompt components](techniques/use-core-prompt-components.md)

## Use the Core Prompt Components <span id="use-core-prompt-components">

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


[← Guide Home](index.md) | [Next: Core Prompt Components →](techniques/use-core-prompt-components.md)
