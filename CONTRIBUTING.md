# @nexdom/pkg-template

After cloning this project, **open it inside its devContainer** using [VSCode](https://code.visualstudio.com/download).

> [!Tip]
> On Windows, prefer the "Dev Containers: Clone Repository in Container Volume" command over opening a folder cloned on the host. Host folders mounted into the container are much slower (mutation tests the most), and clones made with `core.autocrlf=true` before `.gitattributes` was added check files out with CRLF, which fails `vpr check`.

Then, follow the next instructions according to your needs.

_Don't forget to commit your changes using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) messages._

## Development

The following scripts will help you on your daily basis.

All code that's going to be published in the library is inside the `src` folder. Also, it's written in English, so let's try to keep it standardized.

> [!Warning]
> The CI pipeline runs SonarQube analysis and requires a `SONAR_TOKEN` secret to be configured in the repository settings. Without it, the `sonar` step of the workflow will fail.
>
> The CD pipeline uploads the mutation testing results to [Stryker Dashboard](https://dashboard.stryker-mutator.io), where CI downloads them to run only the mutants affected by each PR. This requires enabling the repository on the dashboard and configuring its API key as a `STRYKER_DASHBOARD_API_KEY` secret in the repository settings. Without it, the `mutation-baseline` job of the CD workflow will fail, and the PRs' mutation tests will run every mutant.
>
> **Also, remove this comment after adding these variables.**

- Install dependencies:

```bash
vp install
```

- Check environment missing parts:

> [!Tip]
> This might be useful if you got some error due to a missing command/shims or wrong dependency version.

```bash
vp env doctor
```

- Create shims you might need, like `vpr` and `vpx`:

```bash
vp env setup
```

- Run checks (Lint, formatter and type-check):

```bash
vpr check
# Or
vp run check
```

- Run unit tests with coverage (the same command CI runs):

```bash
vp test --coverage
```

- Run mutation tests:

```bash
vpr test:mutations
# Or
vp run test:mutations
```

Mutation tests run in incremental mode: each run saves its results to `reports/stryker-incremental.json` (gitignored) and the next one only tests the mutants affected by your changes. After changing dependencies or config (`package.json`, `vite.config.ts`, `stryker.config.json`, `tsconfig.json` or `src/__tests__/setup.ts`), which incremental mode doesn't detect, run every mutant again with `vpx stryker run --force`. In CI, PRs start from the results of their base branch on [Stryker Dashboard](https://dashboard.stryker-mutator.io).

- Run architecture checks:

```bash
vpr depcruise
# Or
vp run depcruise
```

- Help with Vite+ resources:

```bash
vp --help
```

## Documentation

The success of this project also depends on the quality of its documentation.

To help you dealing with that, we prepared a `docs` folder, which will be used to generate documentation pages based on markdown files (thanks to `Vitepress`).

> [!Tip]
> Unlike `src`, the `docs` content is written in Portuguese, since it's aimed mostly at Brazilian users. File and folder names stay in English.

But, that's not everything. Since the best documentation is the one you don't have to open, we ask you to use [JSDoc](https://jsdoc.app/about-getting-started) on the methods you intend to expose from the API. That can be easily accomplished by just typing `/**` and `enter` at the row before your `method` or `attribute`.

JSDoc handles markdown pretty well, so you can easily provide rich format documentations, like code examples, right inside your comments.

To check how your markdown pages are going, just...

- Run docs page:

```bash
vpr docs
# Or
vp run docs
```

## Opening a Pull Request

Following [Semantic Release recommendations](https://semantic-release.org/foundation/supported-branching/#trunk-based-development), this project uses [Trunk-Based Development](https://beyond.minimumcd.org/docs/reference/practices/trunk-based-development/). That said, you might want to read the next instructions before creating your branch and submit it as a Pull Request.

Keep in mind that we only have one long-living branch, which is `main` (our _`trunk`_ branch).

Every short-lived branch must aim to reach `main` sometime. Always through pull requests, of course, since branch `main`, also `beta` and `alpha` eventually, are protected against direct push.

### When to use `main` (_`trunk`_)?

The majority of new features, bug fixes and minor updates (like documentations or CI/CD changes) will come from a short-lived branch (named based on its intention, e.g. "`fix-some-method-behavior`").

Short-lived branches, as mentioned before, originate from branch `main`, and will, as soon as possible, go back to `main` through a Pull Request. As soon as the PR is merged, the origin branch must be deleted.

The diagram below illustrates that workflow:

```mermaid
gitGraph:
    commit id: "Initial commit" tag: "v1.0.0"
    branch fix-something
    checkout fix-something
    commit
    commit
    checkout main
    branch some-feature
    commit
    checkout main
    merge fix-something tag: "v1.0.1"
    checkout some-feature
    commit
    commit
    commit
    checkout main
    branch fix-some-other-thing
    commit
    checkout main
    merge some-feature tag: "v1.1.0"
    branch improve-ci-cd
    commit
    checkout main
    merge improve-ci-cd
    merge fix-some-other-thing tag: "v1.1.1"
```

_Exceptions to this flow will be described on [When to use `beta`?](#when-to-use-beta) and [When to use `alpha`?](#when-to-use-alpha)._

### When to use `beta`?

If you're implementing something that's not production ready for sure (a `pre-release`), or method signatures (API) might still change, prefer using `beta`.

Here, what you'll do is create a branch `beta`, from `main`, if it's not already created. Then open your branch from `beta` and send it back (to `beta`) as a PR when it's ready to be tested.

As soon as all changes inside beta are actually production ready, which must not linger, merge `beta` into `main` using a PR.

_Just like any other branch, as soon as the PR from `beta` to `main` is merged, the branch `beta` must be deleted (at least until a new `beta` is needed)._

_Sometimes merging `beta` straight into `main` won't be possible due to some merge conflicts and the protection rule that prevents pushes (including rebases or merge resolving commits) into `main`, `beta` and `alpha`. To solve it, create an intermediary branch, from `beta`, rebase it with `main` and use it to create your PR. Remember to delete both branches, `beta` and the temporary branch, after merge._

The `beta` branch flow should look something like this:

```mermaid
gitGraph:
    commit id: "Initial commit" tag: "v1.0.0"
    branch beta
    checkout main
    branch fix-something
    checkout fix-something
    commit
    commit
    checkout beta
    branch some-great-feature
    commit
    checkout main
    merge fix-something tag: "v1.0.1"
    checkout some-great-feature
    commit
    commit
    commit
    checkout main
    branch fix-something-else
    commit
    checkout beta
    merge some-great-feature tag: "v1.1.0-beta.1"
    branch improve-ci-cd
    commit
    commit
    commit
    commit
    commit
    commit
    commit
    checkout main
    merge fix-something-else tag: "v1.0.2"
    checkout beta
    merge improve-ci-cd
    checkout main
    merge beta tag: "v1.1.0"
```

### When to use `alpha`?

Sometimes, when you don't even have enough resources to test something, like when you've just created a new project/library from a template, or started to prototype a new feature, you need `alpha`.

Create `alpha` from `main` and work on it just like you would on `beta`. The moment your changes become stable enough for starting test phase, promote them to `beta` by creating a new branch `beta` from `main`, if it's not already there, and push `alpha` into `beta` using a Pull Request.

From that moment on, everything should comply according to [When to use `beta`?](#when-to-use-beta) specifications.

The whole flow will look like this:

```mermaid
gitGraph:
    commit id: "Initial commit"
    branch alpha
    branch setup-ci-cd
    commit
    checkout alpha
    branch setup-docs
    commit
    commit
    checkout alpha
    merge setup-docs tag: "v1.0.0-alpha.1"
    merge setup-ci-cd tag: "v1.0.0-alpha.2"
    branch first-feature
    commit
    commit
    checkout alpha
    merge first-feature tag: "v1.0.0-alpha.3"
    checkout main
    branch beta
    merge alpha tag: "v1.0.0-beta.1"
    branch fix-something
    commit
    checkout beta
    merge fix-something tag: "v1.0.0-beta.2"
    checkout main
    merge beta tag: "v1.0.0"
```

## Publishing

This lib and its documentations will be published by pipelines, with no need of human interference.

So that you know, behind the scenes, the following scripts will run to do that:

- Build the library:

```bash
vpr build
# Or
vp run build
```

- Build docs (`docs:build` is a task defined in `vite.config.ts`, not a `package.json` script, so it runs with `vpr`/`vp run`, which also builds the library first):

```bash
vpr docs:build
# Or
vp run docs:build
```
