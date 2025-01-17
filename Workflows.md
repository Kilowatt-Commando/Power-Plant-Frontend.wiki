During the development of this project we used several workflows to automate different steps in our development process. Here is a quick overview of the workflows that we used:

- `test-workflow.yml` - This is one basically runs all the tests within our project to check whether they pass. This includes our Unit / Integration tests via Jest and E2E Tests through PlayWright.

- `build-next-application.yml` - This workflow as its name suggests builds our NextJS project for production, thereby setting up the environment by installed all the necessary packages and then running the npm run build command. Given that the build command validates type-declarations, rules of es-lint and more during its build-steps, this workflow was already a good indicator of whether or not the application is even executable (in production-mode).

* `code-coverage-workflow.yml` - This workflow ran our Jest tests with the `--coverage` flag to collect coverage data from our tests. We then used [CodeCov](https://app.codecov.io/gh/Kilowatt-Commando/Power-Plant-Frontend) to ensure that our new code must have a code-coverage of at least 80% and that the overall code-coverage of our project has to be at least 80% as well. We have also configured CodeCov to be very strict so that the Coverage e.g. within a Pull request may not decrease at all (threshold of 0%). 

* `build-push-docker-image.yml` - This workflow is used to build and then push a new docker-image of our project whenever there is a new push to the main branch. In the beginning this meant that we basically published a new image with the latest tag for every push (Merge-request). Later, we then combined this with our semantic-versioning workflow so that we publish a docker-image with the sem-version of our newest release. This means that the workflow now published new images on both the `latest` tag and the newest release-tag.

* **`semantic-versioning.yml`** - This workflow is personally one of my favorites, because it is responsible for creating new releases based on the changes made since the last release. In other words, whenever there is a commit of type `feat` or `fix` then a new release is triggered by default. Initially we mostly relied on the default configuration for when a release is triggered and what is included in the change-log. Over time we really improved this one, extending the `releaseRules` and `presetConfig`. This way we also specified that other commit types like `test`, `ci`, `chore` and many more to trigger a `patch` release. Similarly, we changed the presetConfig so that all the changes made since the last release are included in the changelog of the release. This means that the changelog then also included commits of type e.g. `ci`, `test` and others.

   Note that, in order to use the semantic-versioning like we do it is of upmost importance to ensure that every commit follows the chosen commit-convention. In our case we decided to use the conventional-commits convention with slight modifications like including `ref` as a shorter version for `refactor`.

* **`Mergify`** - With the help of this app that is automatically triggered based on given rules, we automated merging, assigning of reviewers, updating-branches and more. Personally, I found this one also very interesting because there are so many possibilities as to what can be done. I would like to address some of the key aspects of how we used Mergify to automate some tasks.
   * Auto Merging 
   * Auto Assigning Reviewer
   * Auto Update Branch when base (canary | main) is ahead

The workflows that we have mentioned above are the ones that we relied on the most. In other words, these are the main one that we have used during our development. Eventually, we then added further workflows to make the development process easier by automating certain tasks.

***

As mentioned above, over time we added further workflows that simplified our development process by automating some tasks.

* `auto-create-pr.yml`
* `auto-create-pr-canary.yml`
* `auto-review.yml`- Automatically adds a review to a pull request when it only modifies files that are "allowed". In our case we used this workflow to auto-review pull request in which we modified e.g. our workflows. 