# Branches
## Naming convention
`{issue_number}-{you-branch-name}` (i.e. `3-sonarqube-code-analysis`)

# Commits
## Naming convention
`#{issue_number} - {your commit msg}` (i.e. `#13 - add SonarQube package to maven pom file`)

`[#{issue_number}, #{another_issue_number}] - {your commit msg}` (i.e. `[#13, #14] - add SonarQube package to maven pom file`)

# Code formatting

To follow the code styling conventions of this repository add the pre-commit hook to your local git environment. This will ensure the code gets formatted before you commit anything. 

```bash
git config --local core.hooksPath .githooks/
chmod u+x .githooks/pre-commit
``` 