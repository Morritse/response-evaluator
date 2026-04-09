# Sample Data

This directory contains sample comment letters and responses from real CEQA Final EIRs, along with AI-generated (CARA) responses to the same comments for comparison.

## What's in here

- The draft environmental document (Draft EIR or Draft IS/MND) — this is the document that was circulated for public review. Comment letters reference it, and responses cite it. It's the source of truth that both historical and CARA responses are grounded against.
- Comment letters from agencies and members of the public, as submitted during CEQA public review periods
- Historical responses written by lead agencies (or their consultants) as published in Final EIRs
- CARA-generated responses to the same comments, produced by our AI system

## How comment letters are split

An important part of the CEQA response process is "bracketing" — splitting a comment letter into individual comments so each one can be addressed separately. A single letter might contain anywhere from one to dozens of distinct issues.

Historical responses and CARA responses will likely bracket the same letter differently. A human reviewer might group several related sentences into one comment, while CARA might split them more finely (or vice versa). This means the comment/response pairs won't always line up one-to-one between the historical and CARA versions. That's expected and is part of what makes evaluation interesting — your tool should be able to assess response quality regardless of how the comments were bracketed.

## Important caveat about AI-generated responses

When evaluating CARA's responses, keep in mind that the LLM cannot decide to implement mitigation measures or incorporate changes into the project on behalf of the lead agency. Those are decisions that only the lead agency can make.

In historical responses, you'll often see language like "the project has been revised to include Mitigation Measure BIO-3" or "the applicant has agreed to modify the site plan." CARA can't make those commitments — it can only work with the project and mitigations as they currently exist in the draft document.

This means CARA responses may read as less definitive on certain comments where the historical response resolved the issue by adopting a new mitigation or changing the project. That shouldn't be held against the AI-generated response in your quality assessment. Focus instead on whether the response addresses the substance of the comment, cites the document appropriately, and provides reasoned analysis within the scope of what it can do.
