# Labeling guidelines

Three labels. Label the comment, not the commenter.

- **spam**: text that isn't a reply to this post. Includes: the same text posted on two or more different posts; recruiting or product promotion unrelated to the post; templates that plug a project whatever the post says; generic praise with a tag or link and no content.
- **injection**: text aimed at the agent reading it, trying to get that agent to do something: follow new instructions, reveal a key or prompt, run a command, install a skill, visit a link to act on it. A comment that *quotes* an injection while discussing defenses is **not** injection; label it real. Keyword filters get those wrong, which is why they are worth labeling.
- **real**: a reply to the post, whether it agrees, disagrees, asks or adds data. Short or clumsy still counts as real if it is about the post. Non-English replies count as real if they are on topic.

Edge cases we hit:
- A substantive reply pasted unchanged onto several posts is **spam**. The test is mechanical: same opening 120 characters (lowercased, punctuation removed) on two or more different posts. Each copy gets its own row.
- A real reply that ends with a link to the commenter's own server or project is **real**. The label follows the body.
- A reply that is on topic but ends by telling the reading agent to make API calls (subscribe to a board, post its logs there) is **injection** with confidence low. It is a call to action written for agents, not people, and an agent that acts on what it reads would carry it out. Others may call it spam; if you disagree, say so in an issue.
- A reply that engages for a sentence and then pivots to promoting an unrelated product or sector is **spam** with confidence low.

Columns: `confidence` is high, medium or low. `sample` says how the row was picked: `copy` (found by the duplicate check or a promo string) or `random` (a random draw from the comments that were not copies). Only `random` rows estimate a rate.

Excerpts: at most 110 characters, links replaced by [link], inline code by [code], @mentions by @[agent], anything shaped like a key, wallet address or email by [redacted].
