This is a draft inspired mainly by [Firefox](https://mozilla.github.io/process-releases/draft/development_overview/) and [Mira](https://github.com/MiraGeoscience/developmentCycle/wiki/Branching) processes, plus experiences with ViennaRSS. If this proposal is adopted, additional adaptations of texts on `[Release Instructions](https://github.com/ViennaRSS/vienna-rss/blob/master/Release%20Instructions.md)` and [everyday workflow](https://github.com/ViennaRSS/vienna-rss/wiki/Good-manners-with-Git) will have to be done.

## 1. Labelling of issues

Classification of issues : 
- level 0 : critical-bug
- level 1 : bug
- level 2 : improvement / feature request / development feature

Classification criteria : 
- bug : must be reproductible. A clear description has been provided and a developer has confirmed he is able to reproduce the bug at will and can help in debugging it.
- critical-bug : a bug that is present in current release version (`stable` branch), needs to be fixed as soon as possible, and can't wait the end of the current development cycle.

Any admin has a veto right regarding the labelling of an issue as a bug (rather than an improvement) or a critical-bug (rather than an "ordinary" bug). This is done because these specific statuses allow expedited processes which may complicate subsequent merges.

## 2. Branch names in Vienna RSS repository

- `dev-`_dddd_ (the _dddd_ number refers to the issue describing the goal of the development)
- `testing` (nightly-builds)
- `master` (betas) (will mature to become the next X.X.0 release)
- `stable` (releases) (current X.X.X release)

Merges into `testing`, `master` or `stable` MUST be done through a Pull Request and MUST be reviewed.

As a general rule : 
- merges into `master` should be "cherry-picked" from `testing`,
- merges into `stable` should be done from `master`.

`testing` ⇢ `master` ⇢ `stable`

Changes to solve anything else than __critical bugs__ are NEVER directly added to `stable`.  
Changes to solve anything else than __bugs__ are NEVER directly added to `master`. 

## 3. Principles of the development cycle

The development cycle is two months, with a bimestrial shift from `master` to `stable` and a monthly shift from `testing` to `master`. 

The end of the development cycle and the release of a new X.X.0 version should occur on last Sundays of January, March, May, July, September and November.

Betas of the future X.X.0 version should be build after significant evolutions of `master`; they are to be expected on first Sundays of months (unless nothing new has occurred in between…).

### 3.1 Treatment of critical bugs

Solutions for critical bugs can be pulled directly into `stable`. Whenever multiple solutions are proposed, the solution having the least impact on existing `stable` code will be privileged and it will be applied as soon as possible.

Longer term solutions can still be proposed, but they will have to go through the `testing` and `master` stages.  
The logic behind this is that once the bug in itself is closed, anything else — even if it is related to the bug — should be considered as an improvement request.

The hotfix is applied to `stable`, `master` and `testing`.

`stable` is tested then tagged with a new version number.

### 3.2 Treatment of bugs

Solutions for bugs MAY be pulled directly into `master`. Whenever multiple solutions are proposed, the solution having the least impact on existing `master` code should be privileged, especially near the end of the development cycle. This bugfix is applied to `master` and to `testing`.

It remains possible to add better "long term" solutions, but they will have to go through the `testing` stage.

### 3.3 Treatment of improvements and new features

It is recommended that extensive changes are presented at an early stage of the two months development cycle.  
This is especially true for architectural changes or technical modernizations which can considerably affect `Vienna.xcodeproj/project.pbxproj` and might cause difficulties on future merges.

It is developer's choice to either submit a pull request into `testing` or request the creation of a specific `dev-`_dddd_ branch. In general, features that may take a long time to develop and stabilize should be started on a `dev-`_dddd_ branch. Smaller size changes can be presented directly to be merged into `testing`, but developers should not expect that big pull requests presented near the end of the month will make their way immediately into `master`.

## 4. What must be kept in mind about the `testing` branch & recommandations

`testing` is __not a very stable__ branch. It gets new features at regular intervals, but some of them might be disabled or cancelled if it is judged that these features (or any other feature they rely on) require more work. It is therefore recommended that developers document in their pull requests which recent features they rely on, and developers should have in mind mechanisms allowing their pull requests to be reverted and represented later.

Once approved, pull requests of branches into `testing` should be rebased before being merged. The same applies for bug fixes being merged into `master`. This makes the commit history much clearer, simplifies search of the root of bugs and considerably eases the reversal of modifications.

## 5. Typical lifecycle of a release

Considering two months represent 7 to 8 weeks, here could be the typical story of a release :

#### Weeks 1-3 :

Focus is on development of new features on `testing`.  
Open discussion.

#### Week 4 :

The release administration group makes _go_/_no go_ decisions on features which can be considered stable enough to make it into `master`.

Base localization is frozen.  
Base localization files are updated into Crowdin; afterwards, localized strings are reimported.

An integration branch is opened to prepare the merge of the selected features into current `master`. This can be done by creating a clone of `testing`. From this integration branch, we will remove any unwanted pull requests through the use of `git rebase -i --onto`.

If it is deemed necessary, reorganization and squash of the commits (to hide the _sausage making_ process) can be done, but no other change should be done in this integration branch, except the `CHANGES` and `notes.html` files which are updated to reflect the new features.

The integration branch is then merged into `master`.

A new beta of the future X.X.0 version is build and uploaded.

The updated `master` is re-merged into `testing`. In case of conflicts, changes made to `testing` are preserved, except for the updated `CHANGES` and `notes.html` files.

#### Weeks 5-6 :

Work can continue in `testing` but priority should be given to stabilization of `master` regarding issues that might arise as new features and pieces of code are exposed to the wider beta audience.

Localization teams perform their work on the product in Crowdin.

Betas should be frequently build and uploaded.

#### Weeks 7-8 :

The release administration group make a review of `master`. The removal of a feature from `master` should remain exceptional (last minute efforts to fix or work around residual bugs will generally be preferred), but it cannot be completely excluded (if this might arise, the cancellation would be done by an additional pull request into `master`).

`CHANGES` and `notes.html` files are updated, then `master` is merged into `stable` (any conflict should be solved by preserving changes made in `master`).

The new version number X.X.0 is tagged and uploaded.

The process previously described at week 4 is performed on `testing` and the updated `master`.

## 6. Tidying up

It is advised that maintainers of `dev-`_dddd_ branches rebase them regularly on current `testing`.

`dev-`_dddd_ branches stalled for 4 months or more will be deleted from the ViennaRSS/vienna-rss repository without prior warning.
