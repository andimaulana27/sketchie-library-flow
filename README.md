# Sketchie Library account flow artifact

Internal product artifact for Mahir and Rikuo to review before implementation.

## Recommendation

- Keep the public Library as the free acquisition and SEO surface.
- Add `Library` as a first-class destination in the current signed-in app.
- Preserve lesson and grade intent through sign-up or login.
- Render lessons inside the app using the same catalog and player source of truth.
- Defer a multi-product switcher, Learner billing, household seats, School, and Exam.

## Open locally

Serve the repository root and open:

`/docs/artifacts/library-app-flow/`

The artifact bundles the three Sketchie fonts it needs and loads production Library thumbnails. The whole `library-app-flow` folder can be served as a standalone static preview. It is an internal proposal, not a product route.

## Product decisions requested

1. Keep all 100 published videos free for now?
2. Return to the same lesson inside the app after authentication?
3. Store grade, saved lesson IDs, and last opened lesson only for Phase 1?
4. Remove the $10 Learner checkout promise until billing exists?
5. Defer the product switcher until another signed-in product is real?
