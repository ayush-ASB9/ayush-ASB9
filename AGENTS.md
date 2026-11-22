# GitHub profile README

- `README.md` is Ayush's GitHub profile. The linked projects and portfolios live in other repositories; this repository is not an application.
- There are no package dependencies, pinned runtimes, build steps, test suite, databases, environment files or development servers. Use the orb's existing Git, `gh`, `agent-browser` and Chrome; the lifecycle hooks install nothing.

## Checks

- Run `git diff --check` after edits; it takes less than a second.
- For lifecycle changes, run `bash -n .agents/setup .agents/resume`, then run `.agents/setup` twice and `.agents/resume`. Each hook takes less than a second and must work without interactive input.
- For README changes, render with GitHub's Markdown API after orb activation: `gh api markdown -X POST -F text=@README.md -f mode=gfm -f context=ayush-asb9/ayush-asb9`. It returns HTML in a few seconds; it does not publish the README. Inspect it with GitHub-compatible styling in `agent-browser`, including the collapsed and expanded graveyard and a narrow viewport.

## README constraints

- Keep the terminal aesthetic, humour, career diff and graveyard. Present Ayush as a Commerce student experimenting with AI, not a professional engineer or startup expert.
- Preserve existing public repository, live-project, portfolio and social URLs, including both `https://ayush-asb9.github.io` and `https://ayush.cooking`.
- Describe public projects in short, plain English without invented achievements or capabilities. Keep private projects and stealth hints out of the profile.
