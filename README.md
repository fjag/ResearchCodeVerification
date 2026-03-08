# ResearchCodeVerification

**Does the Code Match the Paper?** A simple workflow that will save you time.

## The Problem

A paper makes claims, a repo is shared to back them up, but how often do we actually verify that the code matches the methods, or that it's reliable enough to build on?

Whether you're reviewing a paper, preparing your own for submission, or deciding if a method is worth investing your team's time in, catching these gaps early matters.

## The Prompt

```
Read paper.pdf and the repo. Work through these in order:

A. PAPER vs CODE: list every methodological claim that doesn't match the implementation. Cite paper sections and file/line.
B. DEPENDENCIES: flag missing packages, unused packages, and version pins that are broken or absent.
```

## What Does the Output Look Like?

You get a structured report that maps specific paper claims to exact code lines. For instance:

- A method described as using log probabilities when the code actually sums raw probabilities
- A threshold of 0.8 in the paper but 0.9 in the code
- Dependencies missing from requirements.txt (e.g., a package is not listed)
- Every package unpinned
- And more

It's the type of information you'd eventually find yourself, but laid out in minutes rather than days.

## Time Savings

Around **20 minutes vs days** of manual "detective" work, typical for me at least.

This isn't replacing careful scientific reading as you should verify the outputs anyway, but it's front-loading the heavy lifting so you can focus on the science and accelerate downstream effort.

## Compatibility

I use Claude Code but the same approach works with any coding assistant that can reason over a full repo and a document together.

## Quick Start

See [workflow.md](workflow.md) for step-by-step instructions.

## License

MIT
