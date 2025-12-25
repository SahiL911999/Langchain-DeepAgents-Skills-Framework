---
name: internet_search
description: Use this skill for generic web research requests; it provides a structured approach to conducting comprehensive research on any topic.
---

# Web Research Skill

This skill provides a structured approach to conducting comprehensive web research using the `internet_search` tool. It emphasizes planning, systematic execution, and evidence-based reporting.

## When to Use This Skill

Use this skill when you need to:
- Research complex topics requiring multiple information sources (e.g., "History of AI", "Latest trends in Bio-tech").
- Gather and synthesize current information from the web.
- Conduct comparative analysis across multiple subjects.
- Produce well-sourced research reports with clear citations.

## Research Process

### Step 1: Create and Save Research Plan

Before executing searches, you MUST:

1. **Analyze the research question** - Break it down into distinct sub-questions.

2. **Write a research plan file** - Use the `write_file` tool to create `research_plan.md` containing:
   - The main research objective.
   - 3-5 specific search queries to run.
   - Key information targets (what exactly are you looking for?).

**Planning Guidelines:**
- **Simple fact-finding**: 1-2 search queries.
- **Comparative analysis**: 1 query per entity + 1 comparison query.
- **Complex investigations**: 3-5 distinct queries.

### Step 2: Execute Research (Sequential)

For each query in your plan, execute the following loop:

1. **Use the `internet_search` tool** to gather information.
   - Query: Specific and keyword-rich.
   - Limit: Keep `max_results` to 5 to avoid information overload.

2. **Save Findings Immediately**:
   - Use `write_file` to save the raw search results or summaries.
   - **Filename convention**: `findings_[topic_slug].md` (e.g., `findings_history.md`, `findings_trends.md`).
   - **Critical**: Do NOT try to remember everything. Write it to disk.

**Execution Constraints:**
- **Max Searches**: Do not exceed 5 searches total unless requested.
- **Filesystem**: Use **relative paths only**. Do not use folders (write files directly to the current directory to avoid permission errors).

### Step 3: Synthesize Findings

After all searches are complete:

1. **Review the findings files**:
   - Use `read_file` (if available) or simply recall the data you just wrote.

2. **Synthesize the information** - Create a comprehensive response that:
   - Directly answers the original question.
   - Integrates insights from all searches.
   - Cites specific sources with URLs.
   - Identifies any gaps or limitations.

3. **Write final report** - Use `write_file` to create `final_report.md`.

## Available Tools

You have access to:
- **write_file**: Save research plans, findings, and final reports to local files.
- **internet_search**: Search the web using Tavily (parameters: query, max_results).

## Best Practices

- **Plan before executing** - Always write `research_plan.md` first.
- **Relative Paths Only** - Use `filename.md`, NEVER `/path/to/filename.md` or `/tmp/...`.
- **Systematic synthesis** - Ensure the final report is a standalone document containing all necessary URL citations.
- **Stop appropriately** - Once `final_report.md` is saved, stop execution.