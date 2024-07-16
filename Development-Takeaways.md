- Feature-branch workflow works well
- Separate branch for additional features and bug fixes
	- Later merged into main branch
	- A commit should cover a _single_ change ⇒ More easily retraced afterwards
- First write code that _works_, then refactor it
	- It doesn't make sense to polish code which is deleted later anyways
- LLMs (ChatGPT, GH Copilot) do a good job for simple to moderately complex tasks
	- `"Only show changes"`: Important when working with larger files
	- Sometimes comments are deleted in the response ⇒ Be careful when copying whole code

- When working with _multiple smaller teams_, **COMMUNICATION** is critical
	- Facilitated by models/interfaces (e.g. DB schema, API routes, UI mock)
	- Should be developed, understood and used across the teams
	- It makes sense to _invest time here in the beginning_
	  ⇒ Makes development _less ambiguous_ and _integration more seamless_ 
- Requirements should be clarified in the beginning and understood by everyone
	- Changes should be acknowledged by all parties
- Tendency that workload grows exponentially until deadline