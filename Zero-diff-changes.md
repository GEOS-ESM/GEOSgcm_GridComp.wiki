# Submitters responsibilities for submitting a PR

## Step 0. Open an issue
Assign the issue to the GCM team leader and only proceed with a PR when the team leader has approved.   It is anticipated that some features will be delayed over significant periods of time while other priorities are addressed in the main development stream.

## Step 1. Update your feature branch from develop

### Option A: If you have never shared your feature branch with anyone, and have not yet pushed it to GitHub
Use `git rebase`
```scritp
% git checkout develop
% git pull origin
% git checkout <feature-branch>
% git rebase develop
```
If there are conflicts, you need to resolve them and commit.  (See ????)

### Option B: Otherwise ...
```script
% git checkout develop
% git pull origin 
% git checkout <feature-branch>
% git merge develop
```
If there are conflicts, you need to resolve them and commit. (See ???)

## Step 2. Build on discover
   1. baseline from head of develop branch
   2. evaluation version from your feature branch 
## Step 3. Perform a 1 day run (Q: do we want to specify which options are selected in `gcm_setup`?)
   1. baseline
   2. evaluation version
## Step 4. Verify results are identical

```diff
- cdo <baseline-exp>/scratch/...   <feature-exp>/scratch/...
```
## Step 3. Create a PR and check that there are no merge conflicts.
   1. If there are merge conflicts, fix them on the feature branch and repeat 2.2, 3.2, and 4 until there are none.
   2. Push your feature branch to github if you have not already.
   3. Create the PR and start the subject with:
   > Fixes #xxx

## Step 5. Add the label "0-diff" in the PR
(probably should include a screen shot here)

Note: _The head of the develop branch may have changed by the time the gatekeepers get to your PR.    Usually this will not affect zero-diff changes, but they may ask you to merge the latest develop into your feature branch and repeat the verification steps above._



# Approval & Merge process

## 0. Automated tests
These are currently minimal, but we expect to implement aggressive testing in the future.    Until automated tests pass, CODEOWNERs and Gatekeepers will generally ignore the PR.

## 1. CODEOWNERs
Each CODEOWNER team will will inspect relevant code changes to ensure that the changes appear sensible and that implementation quality is acceptable.    CODEOWNERs  may request changes.   If nontrivial changes are required, the zero-diff verifications above will need to be repeated.  (And the automated tests will run again.)

## 2. Gatekeepers
The gatekeeper team will perform the following sequence of tests in order.  Once a given test fails, subsequent test will _not_ be performed.   Requestor will be notified of issues vi the PR.

1. 1-day free run (AMIP) with both baseline and feature executables  
   Verify all checkpoint/restart files between baseline and feature experiments are identical
2. 1-day REPLAY with both baseline and feature executables  
   Verify all checkpoint/restart files between baseline and feature experiments are identical
3. 1-day zero-increment REPLAY with feature executable  
   Verify all checkpoint/restart files between baseline and feature experiments are identical
4. Run regress script (regress/gcm_regress.j)  
   Verify "success" status from regress job


## 3. Gatekeeper approves the PR in GitHub
If all tests pass, the gatekeeper team performs the following sequence
   1. Click merge button
   2. Click confirm button
   3. Click delete branch button (deletes feature branch)




