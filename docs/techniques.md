# Prompting Techniques

The following sections describe the techniques for building successful prompts.

- Learn the [core prompt components](#use-core-prompt-components) that comprise a good prompt
- Provide the AI with [examples](#use-examples) of what a useful response looks like
- Use [chain-of-thought](#chain-of-thought) prompting to get the model to reason step-by-step
- [Fine-tune](#fine-tune) the prompt until the output is satisfactory
- Simplify complex, multi-step prompts into smaller subtasks

## 1. Use the Core Prompt Components <span id="use-core-prompt-components">

Use the following core prompt components to create an explicit, well-defined prompt.

**Prompt = [Action/Task] + [Constraints] + [Context] + [Output Format]**

### Action/Task

Clearly state what you want the AI model to do. Be as specific as possible.

Examples:
   - "Write an email to a coworker"
   - "Check a document for broken links"
   - "Summarize the most important points in a PowerPoint slide deck"

### Constraints

Explicitly define what requirements or limitations the response must have.

Examples:
   - "Write 3 to 5 paragraphs"
   - "Use a standard professional tone"
  
### Context

Provide relevant background information that the model must incorporate.

Examples:
   - “This document is intended for experienced full-stack engineers”
   - “Include clear installation instructions”

### Output Format

Define how you want the output to be presented.

Examples:
   - “Include descriptive headings for each section”
   - “Format the document using Markdown”

The following example prompt contains each of these four core prompt components.
 
“Act as a senior technical writer and analyze the provided document to identify areas for improvement. Evaluate the document for clarity, usability, structure, and customer readiness, and suggest specific enhancements that would improve its effectiveness for end users.

Limit your response to 2–3 distinct, actionable recommendations, ensuring each suggestion is concise, relevant, and avoids redundancy."

## 2. Use Examples <span id = "use-examples">

Examples are also known as “few-shot prompting”. They give the model more background that may be difficult to convey through the prompt components alone.

Example:

“Here are some examples of the type of document analysis I’m looking for:

1. Inconsistent terminology: sometimes the document refers to the product as an SDK, but other times it refers to the product by its full name “software development kit”. Use the full name for the first instance and define the acronym, then use the acronym for each instance after. This is a technical writing best practice for defining acronyms.

2. The document structure could be confusing for readers. It mixes feature descriptions with installation instructions. Define the feature first, then explain how to install it and use it. This structure helps guide the reader and is easier to understand.”

## 3. Use Chain-of-Thought Prompting <span id = "chain-of-thought">

Chain-of-thought prompting means instructing the AI to reason through the prompt step-by-step so you can see how the AI came up with its answer.

For example, "explain why you answered the way you did and provide proof through documentation, etc."

You can then determine if its sources and methodology are reasonable.

## 4. Fine-tune the Prompt <span id = "fine-tune">

After building a prompt, test different aspects of the prompt. For example, does the AI's answer change if the context is reworded? Are longer outputs more helpful, or do they provide too much unnecessary detail?

## 5. Simplify Complex Tasks <span id = "simplify-complex-tasks">

Break complex, multi-step tasks into smaller subtasks, then make each task a prompt and run the prompts in order.

Example:

### Task 1

```text
Extract SME feedback from the user guide review file. Format the output into a table in Excel with the reviewer's name and comments.

Input: review_file.pdf
```

### Task 2

```text
Organize feedback by area such as PCIe design, memory, and XGBE.

Input: Task_1_data
```

### Task 3

```text
Provide recommendations for updating the user guide based on the feedback areas.

Input: Task_2_data
```

[← Guide Home](index.md) | [→ Next: Troubleshooting](troubleshooting.md)
