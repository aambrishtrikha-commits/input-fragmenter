# Input Fragmenter

Break massive inputs into optimal fragments for parallel LLM processing, then reassemble coherently.

## Overview

### Problem
You have a 100-page document. Sending it whole = slow + expensive. Naive splitting = broken context.

### Solution: Intelligent Fragmentation

1. **Structural Analysis**: Detect headings, sections, paragraphs, tables
2. **Dependency Mapping**: Which sections reference other sections?
3. **Fragment Planning**: Create self-contained fragments with necessary context
4. **Parallel Dispatch**: Send fragments to N concurrent LLM calls
5. **Coherent Reassembly**: Merge results preserving order and cross-references

### Fragmentation Strategies

| Strategy | When | How |
|----------|------|-----|
| Section-Based | Documents with headings | Split at H1/H2 boundaries |
| Sliding Window | Continuous text | Overlap windows by 20% |
| Entity-Anchored | Data-heavy docs | Keep all mentions of entity together |
| Table-Preserving | Spreadsheet data | Never split a table across fragments |
| Dependency-Aware | Technical docs | Include referenced sections in fragment |

## Topics

`input-processing` `llm` `parallelization` `chunking` `enterprise` `document-processing`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
