## Local Commit Validation

Before we started developing the Power Plant Frontend service we have agreed on a couple of things:
- `conventional-commit convention` - to ensure that we follow this commit convention we have setup husky and commitlint locally to validate each commit using the git pre-commit hook. This means that we can only commit changes when the title follows the commit convention, e.g. `feat: ....`. 

- `eslint` validation before commiting - We have also added eslint checks to the `pre-commit` hook to make sure that the changes that we commit do not validate e.g. react rules. 

- `prettier`- To make sure that we have a uniform format within our Codebase, we have used `Prettier` to format our code respectively. To ensure that we can only commit properly formatted code, we have included this in the `pre-commit` hook as well, which means that the code-changes are formatted using prettier before commiting them. 


## Protection Rules / Merging Strategies 
### Feature Branch -> Main
Over the course of our development we have fine-tuned our protection rules of our main and canary branch. In the beginning we configured the main branch as follows:
- Restrict Deletions
- Require Pull request before merging
  - At least one Reviewer 
- Require Status checks to pass
  - Evaluate Code Coverage Workflow
  - Code Coverage Quality Gate (CodeCov)
  - Build NextJS workflow
  - Run-All Tests workflow
  - Mergify 
- Block force pushes

This meant that we had to create Pull requests to merge changes into the main branch. Also, the above mentioned status checks had to pass so that the Merge was not blocked. This approach worked well, but we decided to take it up a notch by introduction a canary checkout in between feature branches and the main branch.

---
### Feature Branch -> Canary -> Main
The idea behind this change is that we thought it would be better to have the possible of "grouping" a set of changes that do not yet warrant a new release. 

By doing so we now had to merge our feature branches into the canary branch and then merge the canary branch into the main branch eventually. At the same time, we also used the semantic-versioning workflow to semantically version our changes on the canary branch as well. This means that whenever the canary branch was updated -> new commits; the workflow checked whether they warrant a new (pre) release. For example, if the main branch's last release was `v1.2.0` and new changes on the canary were made of type `feat`, then this lead to a new pre-release `v1.3.0-canary.1`. This means that we have more fine-granular pre-releases. We could have also setup a docker-image workflow that builds the project for the canary branch, which is then deployed as a separate instance for testing-purposes, but decided against this, simply because it would take approx. 10 minutes until the changes on the canary branch would be available as a separate instance.

These changes in our Merging Strategy were of course also reflected by our protection rules. We basically extended the main-branch as follows:
- Restrict Creations
- Restrict Updates
- Do not require Reviews
- Added Mergify to Bypass list

This way we could no longer merge into the main branch ourselves. Instead, we had to merge our changes into the canary branch either manually or the Mergify Automations. Then, we had to decide when to merge our changes from the canary branch into the main branch, by adding the `done` label to the given Pull request. By doing so, Mergify then merges the changes from the canary branch into the main branch, automatically. Here is how we configured the protection rules of our canary branch:
- Restrict Deletions
- Require Pull request before merging
  - At least one Reviewer 
- Require Status checks to pass
  - Evaluate Code Coverage Workflow
  - Code Coverage Quality Gate (CodeCov)
  - Build NextJS workflow
  - Run-All Tests workflow
  - Mergify 
- Block Force Pushes

So basically, the protection-rule for the canary branch is more or less the same as the protection rule of the main branch, before we transitioned to this new Merging-Strategy. While the new protection rule of the main branch got more restrictive. 