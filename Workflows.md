During the development of this project we used several workflows to automate different steps in our development process. Here is a quick overview of the workflows that we used:

- `test-workflow.yml` - This is one basically runs all the tests within our project to check whether they pass. This includes our Unit / Integration tests via Jest and E2E Tests through PlayWright.

- `build-next-application.yml` - This workflow as its name suggests builds our NextJS project for production, thereby setting up the environment by installed all the necessary packages and then running the npm run build command. Given that the build command validates type-declarations, rules of es-lint and more during its build-steps, this workflow was already a good indicator of whether or not the application is even executable (in production-mode).

* `code-coverage-workflow.yml` - This workflow ran our Jest tests with the `--coverage` flag to collect coverage data from our tests. We then used [CodeCov](https://app.codecov.io/gh/Kilowatt-Commando/Power-Plant-Frontend) to ensure that our new code must have a code-coverage of at least 80% and that the overall code-coverage of our project has to be at least 80% as well. We have also configured CodeCov to be very strict so that the Coverage e.g. within a Pull request may not decrease at all (threshold of 0%). 

* `build-push-docker-image.yml` - This workflow is used to build and then push a new docker-image of our project whenever there is a new push to the main branch. In the beginning this meant that we basically published a new image with the latest tag for every push (Merge-request). Later, we then combined this with our semantic-versioning workflow so that we publish a docker-image with the sem-version of our newest release. This means that the workflow now published new images on both the `latest` tag and the newest release-tag.

* **`semantic-versioning.yml`** - This workflow is personally one of my favorites, because it is responsible for creating new releases based on the changes made since the last release. In other words, whenever there is a commit of type `feat` or `fix` then a new release is triggered by default. Initially we mostly relied on the default configuration for when a release is triggered and what is included in the change-log. Over time we really improved this one, extending the `releaseRules` and `presetConfig`. This way we also specified that other commit types like `test`, `ci`, `chore` and many more to trigger a `patch` release. Similarly, we changed the presetConfig so that all the changes made since the last release are included in the changelog of the release. This means that the changelog then also included commits of type e.g. `ci`, `test` and others.

   Note that, in order to use the semantic-versioning like we do it is of upmost importance to ensure that every commit follows the chosen commit-convention. In our case we decided to use the conventional-commits convention with slight modifications like including `ref` as a shorter version for `refactor`.

* **`Mergify`** - With the help of this app that is automatically triggered based on given rules, we automated merging, assigning of reviewers, updating-branches and more. Personally, I found this one also very interesting because there are so many possibilities as to what can be done. I would like to address some of the key aspects of how we used Mergify to automate some tasks.
   * `Auto Merging`
     Given that we have set up protection rules that enforces the use of Pull requests to modify the main branch, we had to always merge our changes into the given branch, once all status checks have passed, manually. Since some of our workflows take some time until they have downloaded all the packages and finished their task, this led to the fact that we often had to wait until we could merge. While there is the `Auto-Merge` feature in GitHub were you can pre-define the merge-commit message once merging is no longer blocked, but we wanted to automate this process instead. 
     This means that Mergify re-checked the status of a Pull request on every change (commit, workflow execution, label, ...) to check if all conditions are met. 

   * `Auto Assigning Reviewer`
     Since some members started later with the development we did not have a lot of options when to comes to reviewers. Given that two people work on the Frontend service, we decided to request reviews from each other and if necessary and possible from other people (for awareness and input). To make it more convenient we used Mergify to assign the corresponding reviewer to a given Pull request once all the status checks have passed, assuming that the Pull request is done at that point. This way, Mergify would wait for the review to be submitted to continue merging the Pull request. In case the Pull request was not done at this point in time or is to be merged manually, we could simply add the `manual-merge` label to a Pull request, which stopped the auto-merge behavior of Mergify for this PR.  

   * `Auto Update Branch when base (canary | main) is ahead`
     Since our protection rules include that every branch must be up-to-date before being able to merge, we decided to make the update-branch action automatic. In other words, Mergify re-checked every Pull request whenever the PR itself was updated or when the base-branch was modified. In the latter, it then notified the PR author about the fact that the branch is behind and then auto-updated the branch. This way, all our branches were up-to-date before merging them.  

The workflows that we have mentioned above are the ones that we relied on the most. In other words, these are the main one that we have used during our development. Eventually, we then added further workflows to make the development process easier by automating certain tasks.

***

As mentioned above, over time we added further workflows that simplified our development process by automating some tasks.

* `auto-create-pr.yml`
* `auto-create-pr-canary.yml`
* `auto-review.yml`- Automatically adds a review to a pull request when it only modifies files that are "allowed". In our case we used this workflow to auto-review pull request in which we modified e.g. our workflows. 