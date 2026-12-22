## Current status and plans

glm-acp-agent is in active development and accepts PRs.

Current plans, in addition to incoming PRs and supporting new GLM models, are:
- Going up with acp sdk version: it will be done in multiple steps and contains breaking changes, and will be tested in most popular IDEs to ensure stability. That's the groundwork for adding new features that require later versions of ACPv1 or ACPv2;
- Better handling of edge cases: unstable network, quota reached - for better long-horizon task stability;
- More research into IDE-specific features for smoother experience, where possible;
- Better approach to configuration visibility/configuration than only a set of env variables that currently could be discovered only through documentation;
- More slash commands for feature parrity with good CLIs/harnesses;


## Release cadence

Releases are planned come every 2-3 features or about weekly if there are new features to release.


## ACP protocol and IDE parity

- Stable ACP features are targeted, with priority for more popular/widely adopted features
- Stable IDE-specific extenstions are considered for main IDEs using this implementation (T3 Code, Zed, JetBrains IDEs)
- Experimental ACP/IDE features are cautionally accepted as contributions and may sometimes be implemented, but are of lesser priority than the above






