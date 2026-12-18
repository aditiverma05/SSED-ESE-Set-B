# Submit Set B

1. Open the instructor's **SSED-ESE-Set-B** repository. Select **Fork → Create a new fork**, choose **aditiverma05**, keep the repository name, and create the fork.
2. Use the PowerShell environment in README.md. Publish all three Docker tags listed there and check their visibility in a signed-out browser.
3. The supplied ZIP has no Git ancestry. Use the fork's default branch as the base. Run the following once in the project root. The comparison stops if the instructor's starter differs. Review any differences before continuing.

```powershell
$env:GIT_CONFIG_GLOBAL='D:\ese\setb.gitconfig'
git status --short
git remote add origin https://github.com/aditiverma05/SSED-ESE-Set-B.git
git fetch origin
git remote set-head origin -a
$base=git symbolic-ref --short refs/remotes/origin/HEAD
$starter=git rev-list --max-parents=0 HEAD
git diff --exit-code --ignore-cr-at-eol $starter $base
if($LASTEXITCODE -ne 0){throw 'Review starter differences before rebasing'}
git switch -c solution-set-b
git rebase --onto $base $starter
if($LASTEXITCODE -ne 0){throw 'Resolve rebase before pushing'}
git push -u origin solution-set-b
```

4. On GitHub choose **Contribute → Open pull request** or **Compare & pull request**. Set the base to the instructor's Set B default branch and the head to aditiverma05:solution-set-b. Review Files changed, paste PR_DESCRIPTION.md into the description and create the PR.
5. Submit the fork URL, PR URL and the committed source archive on Moodle, including README, manifests and the evidence folder. Use `git archive --format=zip -o D:\ese\SetB-submission.zip HEAD` to exclude local credentials. Never attach .env.
