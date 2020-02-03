Here is list of questions that you should ask yourself about an API before building a PAWS based collector for it.

* Does the API have a NodeJs SDK?

* What is the authentication method(oauth, etc.)?

* Is there a rate limit? Are there call quotas that might stop collection?

* Do different log types have different endpoints?

* How is pagination handled in the SDK/API? Can you control the number of pages returned? How can you split results with multiple pages across invocations?

