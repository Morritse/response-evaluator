# EIR Response Quality Judge

Build a tool that evaluates the quality of lead agency responses to public comments in CEQA Final EIRs.

## Background

Under CEQA (the California Environmental Quality Act), when a lead agency receives a public comment on an environmental document, it must write a "good faith, reasoned response" in the Final EIR. Some responses are excellent: they cite the document, address the substance, and explain their reasoning. Many are terrible: they dodge, repeat the comment without answering it, or hand-wave. Identifying which is which by hand is slow.

You'll find both good and bad responses in any Final EIR's responses-to-comments appendix on CEQAnet. Sample files are included in this repo (see below).

## The work

Build a tool that takes a comment plus a draft response from a real Final EIR and produces a structured quality assessment:

- Does the response actually address the comment?
- Does it cite the EIR or other source documents?
- Is the tone appropriate?
- Where does it fall short?

Design a rubric, then use an AI model as the judge.

## Sample files

Sample comment/response pairs from real Final EIRs are included in the `samples/` directory. Use these as your primary test data. You're welcome to pull additional examples from CEQAnet if you want more variety.

## Done when

- Your tool produces structured assessments for at least 10 comment/response pairs.
- Your README (update this one) explains the rubric you designed and why.
- You've sanity-checked the AI judge's calls against your own opinion on a handful of examples and documented where you agree/disagree.

## Getting started

1. Use an AI API of your choice (OpenAI, Anthropic, Google, etc.) with your own API key. We'll refund you for API costs.
2. Review the sample files to understand what comment/response pairs look like.
3. Do a bit of background reading on CEQA responses to comments. You don't need to become an expert — just enough to design a sensible rubric.
4. Build your tool, test it against the samples, and iterate on your rubric.

## What to send back

When you're done, please update this README with:

- How to run the tool
- Your rubric and why you designed it that way
- What surprised you
- What you'd do with more time
- How you'd evaluate whether this actually works in practice

Also include:

- A rough total of the hours you spent, so we can compensate you for your time if the flat payment is insufficient. 
- Any questions you'd want to ask us before shipping something like this for real.
