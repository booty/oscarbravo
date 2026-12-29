# Overview 

This is a Rails+React application. It is essentially "Reddit, but with social/dating/flirting options."

# Architecture / Codebase Conventions

- Readability
  - Favor keyword arguments
  - Identifier naming
    - Be descriptive, even verbose.
    - Don't abbreviate. Exception is standard SI unit abbreviations.
    - If a variable represents a quantity of units, the identifier should contain the unit
      - example: `distance_m` not `distance`
- Dependency graph
  - Minimize cyclical dependencies
    - A model should not depend on another model, aside from declared relationships like `has_many` etc
    - Code that depends on multiple models should go into an ApplicationCommand
- Performance
  - Responsive app = happy users
  - Goal (not a hard requirement) for all web/JSON responses is < 100ms 
  - Initial performance goals
    - Assume 50K active monthly users
    - Assume 100 active users per minute
- Postgres 19 is our database of choice
  - We do not need to be portable to other databases
  - Lean into Postgres and Postgres 19-specific features when appropriate

# Documentation

Keep durable project knowledge in version-controlled Markdown under `docs/` so teammates and agents can use it without access to prior sessions. Keep shared agent instructions in this file.

## Finding project knowledge

- Before unfamiliar work, consult [the project knowledge index](docs/README.md). Read only the documents relevant to the task.
- Treat `docs/brainstorming/` as proposals. Verify current behavior against code and tests before relying on a note.

## Maintaining project knowledge

- Follow the [writing guidance](docs/README.md#where-to-write) when recording knowledge. Update the relevant document when behavior changes.
- Use `docs/architecture.md` for system boundaries and data flow, and `docs/conventions.md` for reusable implementation patterns.
- Preserve significant decisions and their rationale in `docs/decisions/`. Capture business rules in `docs/domains/` and recurring pitfalls in `docs/learnings.md`.
- Create files only when there is useful content. Index new documents in `docs/README.md` with a short description. Prefer updating an existing entry and linking to it over duplicating guidance.
- Keep entries concise and understandable without chat history. Omit session logs, temporary progress, secrets, and sensitive personal data.
- Include related documentation changes in the same commit as the implementation.

# Rails 8/8.1

Rails 8.1 is our target. Much online Rails documentation may omit newer Rails 8/8.1 features so be sure to consider newer features from those releases when making architecture decisions.

- Rails 8.0 release notes: https://guides.rubyonrails.org/8_0_release_notes.html
- Rails 8.1 release notes: https://guides.rubyonrails.org/8_1_release_notes.html
  
# ApplicationCommand Pattern

- Define `ApplicationCommand` in `app/commands/application_command.rb` with `private_class_method :new` to prevent direct instantiation.
- Group subclasses by domain. For example, `app/commands/posts/publish.rb` defines `Posts::Publish < ApplicationCommand`.
- Expose one public class method, `.perform`, with explicit keyword arguments. Call it directly, e.g. `Posts::Publish.perform(post: post, actor: current_user)`.
- Keep commands stateless. Use arguments and local variables for each call. Pass values explicitly to private class methods. Never store per-call data in instance or class variables.
- Return the useful value directly and raise exceptions on failure. Keep HTTP concerns such as rendering and redirects in controllers.
- Use an explicit transaction when multiple database writes must succeed or fail together.
- Test `.perform` through its return value, side effects, and failure cases in the matching spec, e.g. `spec/commands/posts/publish_spec.rb`.
