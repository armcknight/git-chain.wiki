Welcome to the git-chain wiki!

My personal wishlist for this project:

- [ ] `pull`, with options like `--rebase`/`--ff-only`
- [ ] `reset`: reset local branches to whatever is on their upstream counterparts'; option for `--hard`
- [ ] `diff`/`difftool`: invoke `git diff`/`git difftool` against the previous branch in the chain from the current one
    - for `diff` only, allow `--stat`/`-U0` options
- [ ] `revert`: go through each branch and `reset --hard` to its entry in `reflog` before the merge
- prs
    - [ ] `pr create`: create a chain of PRs using `gh pr create --web --base`
    - [x] in the `git chain` listing of branches, show PR urls next to branches that have one: https://github.com/dashed/git-chain/pull/40
- [ ] with `push`, show "already up to date" if there was no need to push
- [ ] allow skipping more than one at a time with `next`/`prev`, or going to head/tail of chain
- [ ] command to check out a new branch before/after the current branch in the chain
- [ ] terminal completions that cycle through the branches for eg `git chaincheckout`