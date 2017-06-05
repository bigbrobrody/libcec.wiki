https://stackoverflow.com/questions/6022302/how-to-apply-unmerged-upstream-pull-requests-from-other-forks-into-my-fork

Configure Git for Notepad++
Run Git Bash and then
<code>cd ~
#vim .bashrc</code>

Use whichever of the following lines is appropriate to your install:
<code>echo alias notepad="/c/Program\ Files\ \(x86\)/Notepad++/notepad++.exe" > .bashrc
echo alias notepad="/c/Program\ Files/Notepad++/notepad++.exe" > .bashrc
</code>


Add the following to .git/config:
<code>[remote "upstream"]
url = https://github.com/Pulse-Eight/libcec.git
fetch = +refs/heads/*:refs/remotes/upstream/*
fetch = +refs/pull/*/head:refs/remote/origin/pr/*
</code>

Then in Git Bash to list and merge a pull request in the upstream repository:
<code>git fetch upstream
git merge master origin/pr/xxx
</code>
Where xxx is the number of the pull request to be merged.