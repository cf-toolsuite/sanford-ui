# sanford-ui

The user interface for [Sanford](https://github.com/cf-toolsuite/sanford), built with Spring Boot and Vaadin. It lets
people upload, search, summarize and chat with documents. Sanford itself does the work.

## Commands

Use Java 21 and Node.js.

```bash
npm install @vaadin/hilla-lit-form @vaadin/hilla-react-signals
./gradlew clean build -Dvaadin.productionMode=true   # the same as CI
```

To run it, start Sanford on port 8080 and follow `docs/RUN.md`.

## Rules

- Screens are in `src/main/java/org/cftoolsuite/ui/view/`, and calls to Sanford in `client/`.
- A change to a request or response must match Sanford's API. Check that repo first.
- `package.json` is made by the build and ignored by Git. Its Vaadin versions must match `vaadinVersion` in
  `gradle.properties`; `docs/RUN.md` explains what breaks when they differ.
- Ask before running `deploy-on-tp4cf.sh`, which changes a real foundation, or `prune.sh`, which deletes `docs/`,
  `.github/` and `README.md` from the working folder.
- This repo is public. Never commit a real foundation address, password or token.
- Dependency updates come from Renovate. Leave them to their own pull requests, unless a security fix needs one.
- There are no tests yet. Say in the pull request how you checked your change.

## Changes

Work on a branch and open a pull request against `main`. CI builds every push.
