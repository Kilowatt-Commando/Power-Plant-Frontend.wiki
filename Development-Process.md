### Local Commit Validation

Before we started developing the Power Plant Frontend service we have agreed on a couple of things:
- `conventional-commit convention` - to ensure that we follow this commit convention we have setup husky and commitlint locally to validate each commit using the git pre-commit hook. This means that we can only commit changes when the title follows the commit convention, e.g. `feat: ....`. 

- `eslint` validation before commiting - We have also added eslint checks to the `pre-commit` hook to make sure that the changes that we commit do not validate e.g. react rules. 

- `prettier`- To make sure that we have a uniform format within our Codebase, we have used `Prettier` to format our code respectively. To ensure that we can only commit properly formatted code, we have included this in the `pre-commit` hook as well, which means that the code-changes are formatted using prettier before commiting them. 


### Protection Rules / Merging Strategies 
