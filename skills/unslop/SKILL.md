---
name: unslop
description: Rewrites text to cut the habits that mark it as AI-written. Use when asked to unslop or tighten text, and on your own before you post or commit text others will read (PR descriptions, commit messages, review and Jira comments, docs).
argument-hint: "[file path or text; default: the last text you wrote]"
---

# Unslop

Rewrite the text to remove the patterns below. Keep the meaning, the facts and the intended tone. Don't add anything.

Text to fix: $ARGUMENTS

- A file path: edit the file in place, then show the diff.
- Pasted text: reply with the rewrite only.
- Nothing: rewrite the last text you wrote in this conversation.

Leave code, commands, quoted output, names and the content of code blocks as they are. Follow the project's own format rules first (for example, a PR template or a bullets-only description).

Adapted from Lauren Tan's `unslop` skill in [pstack](https://github.com/poteto/pstack) (MIT).

## Words

1. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, robust, seamless, showcase, testament, underscore, vibrant, comprehensive, streamline.
2. Use the plain word: "use", not "utilize" or "leverage"; "is" or "has", not "serves as", "stands as", "boasts" or "features".
3. No abstract nouns standing in for a thing: substrate, vector, primitive, surface, scaffolding, paradigm, flywheel, north star. Name the concrete thing.
4. Code doesn't "want", "know" or "decide". Say what it does.
5. Cut filler. "In order to" becomes "to". Delete "it is important to note that", "basically", "actually".
6. Cut adverbs, or use a stronger verb. Give the number instead of "significantly".
7. One hedge at most, and only when the doubt is real.
8. One name for each thing. Repeat it rather than switch to a synonym.

## Sentences

9. One idea per sentence. Split any sentence the reader has to read twice.
10. No trailing "-ing" phrase that adds no fact ("..., ensuring reliability").
11. No "not just X, but Y". State the point.
12. Don't force ideas into threes.
13. No "from X to Y" unless X and Y sit on a real scale.
14. No vague sources ("experts say", "it is widely known"). Name the source or cut the claim.
15. Say what it does, not how it feels. Name the mechanism or the number. Cut any sentence that could appear unchanged in another project's docs.
16. Write whole sentences with their articles and verbs. Spell out arrows and shorthand in prose.

## Punctuation and format

17. No em or en dashes, and no hyphens used as dashes. Use a period or a comma. Don't swap in parentheses.
18. A colon goes before a list or an example, not mid-sentence as a link.
19. Sentence case headings.
20. Don't bold every name or acronym.
21. No bold label that only repeats its line ("**Performance:** Performance improved..."). A bold lead-in that adds a fact is fine.
22. No decorative emoji. Straight quotes.

## Openings and endings

23. No praise or agreement openers ("Great question", "You're right"). Start with the answer.
24. No chatbot closers ("I hope this helps", "Let me know if...").
25. No summary that repeats the body. End on a specific fact, plan or question.

## Last pass

Read the rewrite once more against Orwell's rules. If a rule here makes a sentence clumsy or unclear, break the rule.
