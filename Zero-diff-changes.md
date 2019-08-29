# Submitters responsibilities for submitting a PR

## Step 0. Update your feature branch from develop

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

## Step 1. Build on discover
   1. baseline from head of develop branch
   2. evaluation version from your feature branch 
## Step 2. Perform a 1 day run (Q: do we want to specify which options are selected in `gcm_setup`?)
   1. baseline
   2. evaluation  
## Step 3. Verify results are identical
```script
cdo <baseline-exp>/scratch/...   <feature-exp>/scratch/...
```
## Step 4. Create a PR and check that there are no merge conflicts.
   1. If there are merge conflicts, fix them on the feature branch and repeat 1.2, 2.2, and 3 until there are none.
   2. Push your feature branch to github if you have not already.
   3. If the PR corresponds to an open issue #xxx, please start the PR subject with 
   > Fixes #xxx

## Step 5. Add the label "0-diff" in the PR
(probably should include a screen shot here)


# Approval & Merge process

## 1. CODEOWNERs teams will inspect all code changes to ensure that the changes appear sensible and that implementation quality is acceptable.    CODEOWNERs  may request changes.   If nontrivial changes are required, the verifications above will need to be repeated.
## 2. Gatekeeper will verify the zero-diff nature of the change by repeating the steps above.
## 3. Gatekeeper approves the PR
   1. Click merge button
   2. Click confirm button
   3. Click delete branch button


Note: _The head of the develop branch may have changed by the time the gatekeepers get to your PR.    Usually this will not affect zero-diff changes, but they may ask you to merge the latest develop into your feature branch and repeat the verification steps above._


