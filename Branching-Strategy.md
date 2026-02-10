**Overview**

Our team uses a simple branching strategy to stay organized and avoid conflicts. This process helps keep the main branch stable while allowing team members to work on new features at the same time.

**Main Branch**

The main branch is the production branch and always contains stable code.

We do not make direct commits to main.

All changes must go through a pull request and review before being merged.

**Feature Branches**

All new work is done in feature branches that are created from main. These branches are used for new features, bug fixes, or updates.

**Branch Naming**

Branch names should include:

* the type of work

* the creator’s name

* a short description of the task

**Format:**

type/name/description


**Examples:**

* feature/tom/create-trip
* bugfix/sam/fix-login
* docs/bob/update-readme


Team members should regularly pull updates from main into their feature branches to stay up to date to reduce merge issues.

**Pull Requests & Reviews**

When a feature is finished, a pull request is opened to merge the feature branch into main.

Each PR:

* Includes a short description of the changes

* Must be reviewed by at least one team member

* Reviewers check that the code works correctly, is easy to read, and follows team coding rules. Any feedback must be fixed before approval.

**Merge & Deployment**

After a PR is approved:

* The branch is merged into main

* GitHub Actions runs automated checks

* The project is automatically deployed through Render if all checks pass

**Why This Strategy Helps**

This branching strategy helps the team stay organized and avoid confusion while working on the project at the same time. Keeping new work in feature branches makes the codebase more modular, since each branch focuses on one specific task or change. This separation makes debugging easier because when something breaks, it is clearer which pull request is affecting the issue. Using pull requests and reviews allows team members to check changes before they are merged to help catch mistakes early. Regularly pulling updates from main into feature branches also helps prevent large merge conflicts. 