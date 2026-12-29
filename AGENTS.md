# Overview

This is a Rails+React application. It is essentially "Reddit, but with social/dating/flirting options."

# Architecture / Codebase Conventions

## Readability and simplicity

- Favor keyword arguments, including in private helpers.
- Use descriptive identifiers. Spell words out except for standard unit symbols and established technical abbreviations such as `id`, `url`, `api`, and `uuid`.
- Include units in identifiers for measured quantities, e.g. `distance_m` and `timeout_ms`.
- Choose the simplest implementation that meets current requirements. Follow established Rails and project conventions.
- Prefer explicit code over metaprogramming. Add dependencies or architectural layers only when existing tools and patterns fall short.
- Keep changes focused. Avoid unrelated refactoring and speculative abstractions.

## Domain boundaries and dependency direction

- Design for a modular monolith. Give each business domain clear ownership of its data and rules.
- Use consistent domain namespaces across commands, queries, and jobs. Depend on public interfaces and avoid cycles between domains.
- Pass dependencies and execution context such as the actor or viewer explicitly. Avoid mutable global and class-level state.
- Keep controllers focused on HTTP concerns. Controllers and jobs can invoke commands.
- Use an `ApplicationCommand` for business operations that coordinate multiple models.

## Active Record and queries

- Models own their validations, associations, scopes, and domain behavior. Prefer declared associations when navigating related records.
- Avoid direct dependencies between unrelated models and prevent dependency cycles. Models must never invoke commands.
- Keep callbacks predictable and local to the model. Use commands for workflows, changes to unrelated records, and external service calls.
- Extract complex, reusable reads into query objects. Query objects must never mutate application state.

## Privacy and authorization

- Enforce authorization on the server. Apply equivalent access rules to HTML and JSON endpoints.
- Centralize reusable authorization and visibility rules. Apply them consistently across queries, feeds, search, notifications, and caches.
- Account for record visibility, blocking, and privacy settings when reading or changing data.
- Treat personal information and user-generated content as potentially sensitive. Keep sensitive data out of logs and explicitly select attributes for JSON responses.
- Test unauthorized access and cross-user data isolation.

## Database integrity

- Target PostgreSQL 19. Use PostgreSQL-specific features where appropriate. Portability to other databases is unnecessary.
- Enforce invariants with foreign keys, `NOT NULL`, unique indexes, and check constraints where appropriate. Mirror important constraints with model validations for useful errors.
- Consider concurrent writes and race conditions. Back uniqueness requirements with database constraints or unique indexes.
- Prefer reversible migrations. Change a shipped schema through a new migration. Never edit a shipped migration.
- Keep schema changes compatible with application versions running during deployment. Separate substantial data backfills from schema migrations.

## Transactions and concurrency

- Assume concurrent execution and duplicate delivery. Make retryable operations idempotent.
- Keep transactions short and avoid external I/O inside them.
- Defer side effects that depend on committed data until the transaction commits.
- Plan for partial failures and recovery. Acquire locks in a consistent order to reduce deadlocks.

## Background jobs

- Keep jobs thin. Delegate business operations to commands and pass minimal, serializable arguments.
- Account for retries and records that changed or disappeared after enqueueing.
- Process large datasets in bounded batches that can resume after interruption.

## Operational safety

- Preserve compatibility with previously enqueued jobs and published API contracts.
- Define cache invalidation before introducing caching. Include relevant authorization and personalization context in cache keys.
- Make significant business operations observable through structured events or logs. Never silently swallow exceptions.

## Performance

- Aim for server-side response times under 100 ms for HTML and JSON. Treat this as a goal. Assume 50,000 monthly active users and 100 active users per minute initially.
- Avoid N+1 queries and unbounded collection loads. Paginate large result sets and push filtering, aggregation, and sorting into PostgreSQL where practical.
- Consider indexes for new query patterns. Weigh query plans against the cost of additional writes.
- Measure before introducing caching or complex optimizations.

# Implementation and verification

## RuboCop

- Run `bin/rubocop -a --force-exclusion <files>` on Ruby files you create or modify. Pass explicit paths to limit autocorrection to those files.
- Review the diff for unrelated edits, preserve other contributors' changes, and resolve remaining offenses in scope. Recheck with `bin/rubocop --force-exclusion <files>`.
- Get explicit permission before using `-A`, which includes potentially unsafe corrections.
- Respect the project's Rails Omakase configuration. Never disable cops or change configuration solely to silence an offense.

## Testing

- Use RSpec for Ruby tests. Add or update specs for behavior changes. For bugs, reproduce the failure with a spec first when practical.
- Exercise public behavior. Prefer request specs over controller specs.
- Keep specs deterministic and independent of execution order. Create only the records each example needs.
- Avoid real external network requests and arbitrary sleeps.
- Run relevant specs during development and the full suite with `bundle exec rspec` before completing substantive changes when practical.
- Report failures and any verification you could not complete.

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

# Postgres 19

Postgres 19 is our target. Much online Postgres documentation may omit newer Postgres features so be sure to consider newer features from recent Postgres releases.

- Postgres 19 release notes: https://www.postgresql.org/docs/release/19.0/
- Postgres 18 release notes: https://www.postgresql.org/docs/release/18.0/
- Postgres 17 release notes: https://www.postgresql.org/docs/release/17.0/

# ApplicationCommand Pattern

- Define `ApplicationCommand` in `app/commands/application_command.rb` with `private_class_method :new` to prevent direct instantiation.
- Group subclasses by domain. For example, `app/commands/posts/publish.rb` defines `Posts::Publish < ApplicationCommand`.
- Expose one public class method, `.perform`, with explicit keyword arguments. Call it directly, e.g. `Posts::Publish.perform(post: post, actor: current_user)`.
- Keep commands stateless. Use arguments and local variables for each call. Pass values explicitly to private class methods. Never store per-call data in instance or class variables.
- Return the useful value directly and raise exceptions on failure. Keep HTTP concerns such as rendering and redirects in controllers.
- Use an explicit transaction when multiple database writes must succeed or fail together.
- Test `.perform` through its return value, side effects, and failure cases in the matching spec, e.g. `spec/commands/posts/publish_spec.rb`.
