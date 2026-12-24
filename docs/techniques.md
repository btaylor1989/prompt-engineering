# Techniques

The following sections describe the techniques for building successful prompts.

- Learn the [core prompt components](#use-core-prompt-components) that comprise a good prompt.
- See [examples](#use-examples) of well-engineered prompts that use the [core prompt components](use-core-prompt-components.md)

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

## Use Examples <span id = "use-examples">

Examples are also known as “few-shot prompting”. They give the model more background that may be difficult to convey through the prompt components alone.

Example:

“Here are some examples of the type of document analysis I’m looking for:

1. Inconsistent terminology: sometimes the document refers to the product as an SDK, and other times it refers to the product by its full name “software development kit”. Use the full name for the first instance and define the acronym, then use the acronym for each instance after. This is a technical writing best practice for defining acronyms.

2. The document structure could be confusing for readers. It mixes feature descriptions with installation instructions. Define the feature first, then explain how to install it and use it. This structure helps guide the reader and is easier to understand.”

The document is intended for external customers using a technical product (for example, an SDK or SoC).

Present your recommendations as a numbered list, with each item including a brief rationale."


[← Guide Home](index.md) | [Next: Core Prompt Components →](techniques/use-core-prompt-components.md)
