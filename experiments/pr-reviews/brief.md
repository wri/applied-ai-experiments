---
title: "Testing automated code reviews"
type: evaluation
status: done

targets: infra
themes:
  - evals
  - cost-perf
tags:
  - model-routing

demo:
  enabled: false
---

# Testing automated code reviews

> An experiment testing how good AI-generated code reviews are for GitHub pull requests

## Before

### What problem or question does this address?

At WRI, all code resides in Github and most code changes use pull requests. These are usually reviewed by humans, but many humans tend to just say "LGTM" (looks good to me) and this practice becomes more of a checkbox rather than actual review of the code.  Some folks give useful detailed feedback.

Hard to change people's behavior, but much easier to add AI generated code reviews, which tend to have useful comments.  For this experiment, we evaluated [Github Copilot](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review), [pr-agent](https://github.com/The-PR-Agent/pr-agent), and a few other automated PR code review tools.

The experiment asks whether AI generated reviews are a good replacement for human reviewers, and the tradeoff between Copilot and PR-agent.

### What does this experiment actually do?

Evaluated Github Copilot and PR-agent against each other as well as against humans.  For human side, WRI has extensive experience with what human reviewers did (usually LGTM) and how long reviews took (usually more than a day, and sometimes humans had to be poked daily).

We collected qualitative feedback from few observers about the behavior of Github Copilot reviews as well as PR-agent reviews.  We also examined a few other AI ode review tools.

### What signals are we looking for?

- Are AI-generated code reviews (either by Github Copilot or PR-agent) better than humans?
- Do Github Copilot and PR-agent produce significantly different reviews from each other?
- Which is cheaper between Github Copilot and PR-agent?
- Are there other AI PR code review tools better for WRI needs?

### What are the boundaries?

- The experiment focuses on GitHub PR code reviews. There are tools that review local Git commits, but they are out of scope.
- pr-agent has been set up primarily in the WRI `.github` repository, with an OpenRouter key created and stored in GitHub as an organization secret, explicitly enabled for some repos. Other repos wanting this need to add a small shim pr-agent GitHub workflow and grant the org secret access to the repo.
- We did not investigate how to get the-pr-agent to have code reviews similar to GitHub reviews when they were different.
- The environmental effects of using a smaller or more specialized model were not measured.

---

## Learnings

- The-pr-agent works well enough for most WRI needs and has been enabled on multiple WRI repositories.

---

## After

**Outcome:** Confirmed that the-pr-agent works and we have deployed it to many WRI repositories.

### Signal check

- **Are AI-generated code reviews better than humans? — Confirmed.** Most human reviews are LGTM, and AI-generated reviews generally have some useful comments.  On average, AI-generated reviews are better.
- **Do Github Copilot and PR-agent produce significantly different reviews from each other? — Unclear.** For some reviews they produce the exact same output, but for others they raise different issues (both valid).  pr-agent can be configured for different models, and it's possible they will have different/better reviews.
- **Which is cheaper between Github Copilot and PR-agent? — Confirmed: pr-agent is cheaper.** Github copilot charges $20/user/month, and pr-agent is configured for Openrouter keys with less expensive models, e.g. "DeepSeek v4.1 flash 1017".  This model is significantly cheaper than Github.  The cost per repository and PR
varies quite a bit, but folks should plan for $5/month per repository.
- **Are there other AI PR code review tools better for WRI needs? — Inconclusive.** There are other AI PR code review tools available, and some of them produce better results, but they are less mature than the-pr-agent, so unclear if they are better.  Also, the-pr-agent can be customized per project and it may be possible to get similar benefits by adjusting its prompts.

### What happened?

The-pr-agent was added to first one repository. Passing that test, it was added to more individually, and finally deployed to central WRI `.github` repository with shims in each individual repository.  This federated model allows for the most of the code to live in a central place while allowing it's use by multiple repositories.  As soon as the central code is changed, all new PRs in the affected repositories get the new definition.

There is also a central organization level Github secret `OPENROUTER_PR_AGENT` that is applied to several individual repositories.  There is an OpenRouter key created for pr-agent (shared by all WRI repositories)
that is used for this purpose.

### What would you recommend?

All WRI repositories should be using this.  There are two tasks to add a new repository
1. Copy the shim from any of the repositories.  E.g. [AskWRI](https://github.com/wri/askwri/blob/qa/.github/workflows/pr-agent.yml).
1. Add the repository to the organization [secret](https://github.com/organizations/wri/settings/secrets/actions/OPENROUTER_PR_AGENT).


### What decisions and tradeoffs came up along the way?

1. Although pr-agent reviews were different from Github reviews, they were deemed good enough and the cost is significantly cheaper than Github Copilot.  It's fine to enable both Github Copilot reviews as well for folks with Github Copilot license.
1. pr-agent seems like a good tradeoff between quality and existing for a long time (so unlikely to go away).  And pr-agent allows for some customizability adding a `.pr_agent.toml` file at the root of the repository. As some newer AI based review tools improve and are deemed stable, it may be worth switching away from pr-agent to the new tool.
