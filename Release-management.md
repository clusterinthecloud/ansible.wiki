We have multiple live versions of CitC. This is required since if a cluster was created against, e.g. CitC 2 the infrastructure and configuration of the mgmt node will require all compute nodes to be created in a compatible state. Therefore we must maintain a branch in this Ansible repo as long as there may be corresponding installations.

To make his work we have a git branch in the Ansible repo which is named for the major version of the software, e.g. "2". We put tags on these branches as we release (e.g. "2.3.1") following SemVer and these version are kept in sync between the terraform and Ansible repos.

In the short term we have clusters already running which are implicitly using version 2 of CitC but are currently configured to pull the "master" branch of the Ansible repo. This means that we must make sure that for now, the "master" branch is compatible with the three-subnet version 2 of CitC. Development and bugfixing should happen on the "2" branch and then it should be fast-forward merged with master to ensure that they are always identical:

```bash
git checkout 2
git touch foo
git add foo
git commit -m "add new foo"
git checkout master
git merge 2 --ff-only
git push --all
```