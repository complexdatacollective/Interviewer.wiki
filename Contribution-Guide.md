This page is meant to function as a set of general principles for the code that is contributed to the Network Canvas suite of apps (Network Canvas, Server, and Architect). These principles are designed to help us meet our overall goals: to have software that is easy to develop, easy to extend, and easy to debug.

Contributions from any team members are welcome, but please discuss your idea on Slack first!

## Contribution Rules

1. **Code should be self-documenting, and as far as-is possible, self-explanatory.**
1. **Components should gracefully handle invalid/incorrect properties.** Incorrect properties should not cause a component (or the app) to fail.
1. **No speculative implementation.** Not ever.
1. **No committing to master.** If you are under pressure, or need to fix something _that_ quickly, something else has gone wrong in our process.
1. **There are no stupid questions.** No one is expected to know everything. Speak up early if there's something you're not sure about, or even if you just want a sound board to help shape a new idea.
1. **Don't be afraid to refactor!** Just because a set of functionality was implemented a certain way at a certain point in time doesn't mean that it is still the best way to do it now. If you are implementing functionality that changes the scope or meaning of one or more components - consider refactoring!