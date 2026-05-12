# Part 4: Technical Communication

## Task 4.1: Scenario Response

**Reviewer question:** "Why did you choose this specific PR over the others? What made it comprehensible to you, and what challenges do you anticipate in implementing it?"

---

I chose PR #3877 (the web plugin `readonly` option) for a few concrete reasons that come down to scope, clarity, and my own background.

First, the problem statement is unambiguous. The PR description names a specific security gap — write endpoints are open by default — and specifies an exact fix: a boolean config flag that defaults to safe. That kind of tightly scoped, well-motivated change is much easier to implement correctly than an open-ended refactor or a performance improvement where the success criteria are fuzzy.

Second, my background makes this PR approachable. I have worked with Flask before and understand how its application config dictionary (`app.config`) is used to share state between the app setup phase and individual request handlers. I also understand how beets' configuration system works at a conceptual level — plugins read values using `self.config['key'].get(type)` with an optional default — from reading the codebase. Combining these two pieces of knowledge means I can see exactly where the change needs to happen without having to excavate unfamiliar abstractions.

Third, the testing surface is clear. The PR touches one plugin, one config key, and two HTTP methods. Writing tests is a matter of setting up a Flask test client, exercising the endpoints under each config state, and asserting HTTP status codes. There is no ambiguity about what "passing" means.

The challenges I anticipate are more subtle than the core implementation. The trickiest part is making sure the config value is read and frozen into Flask's app config at the right point in the plugin lifecycle — too early and beets config may not be fully loaded; at request time and you risk inconsistency across requests. I would need to trace the exact moment `app` is created and the Flask server starts to confirm where `app.config['READONLY']` should be set. The second challenge is backward compatibility: because this is a breaking change for existing users who rely on DELETE or PATCH, the implementation needs to emit a clear deprecation message or document the migration path so users aren't left debugging silently broken workflows.

To overcome these, I would start by reading the existing web plugin's startup code carefully to find where `app` is initialized, then set the readonly flag immediately after that point. I would also look at how other beets plugins handle boolean config defaults to copy the idiomatic pattern rather than invent my own.
