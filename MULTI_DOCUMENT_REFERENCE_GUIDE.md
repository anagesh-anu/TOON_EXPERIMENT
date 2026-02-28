# Multi-Document Reference Agent Guide

## Overview
The agent now supports multi-step document references, allowing it to automatically follow document references to provide comprehensive answers.

## How It Works

### Agentic Loop
The `ask_agent()` function implements an agentic loop that:

1. **Initial Query**: User asks a question
2. **LLM Analysis**: The LLM decides which TOON file(s) to read
3. **Document Reading**: The agent reads the referenced file
4. **Reference Following**: If the document mentions other files to refer to, the LLM recognizes this and makes additional tool calls
5. **Iteration**: Steps 2-4 repeat until all referenced documents are read
6. **Final Answer**: The LLM synthesizes information from all read documents to provide a comprehensive answer

### Example Workflow

**User Question**: "What are the documents that need to be referred for energy policy?"

1. Agent reads: `energy_policy.toon`
   - Content: "To find the required documents for energy policy please refer Appendix 1 toon file"

2. Agent recognizes the reference and reads: `Appendix_1.toon`
   - Content: "Appendix 1 has these documents to read: Appendix 1.a, Appendix 1.b, Appendix 1.c"

3. Agent may continue reading sub-referenced documents if needed

4. Agent synthesizes all information and provides final answer

## Key Features

- **Automatic Reference Following**: Intelligently recognizes document references and follows them
- **Loop Protection**: Maximum iterations limit (default: 10) prevents infinite loops
- **Verbose Mode**: Optional verbose output for debugging
- **Dynamic File Discovery**: Automatically detects all `.toon` files in the knowledge folder

## Usage

```python
# Basic usage
answer = ask_agent("Your question here")

# With verbose output for debugging
answer = ask_agent("Your question here", verbose=True)
```

## Configuration

### Maximum Iterations
Modify the `max_iterations` variable in `ask_agent()` to change the maximum number of document-reading iterations:
```python
max_iterations = 10  # Current default
```

## System Prompt
The agent's behavior is guided by the system prompt which includes:
- Available TOON files
- Instructions to follow referenced documents
- Requirement to answer only from TOON file content
- Instruction to track all documents read

## File Structure
```
knowledge/
├── energy_policy.toon
├── Appendix_1.toon
├── Appendix_1.a.toon (if exists)
├── customer_feedback.toon
└── Appendix_2.toon
```

## Notes
- Ensure referenced documents exist in the `knowledge/` folder
- Use consistent naming conventions for file references
- The agent will report missing files with available alternatives
