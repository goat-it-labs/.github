# Shared rulesets

Organization-wide rulesets need GitHub Team. On the Free plan, this folder is the source of truth and each ruleset is applied repository by repository.

Create a ruleset on a repository:

```bash
gh api -X POST repos/goat-it-labs/<repo>/rulesets --input rulesets/main.json
```

Update an existing one:

```bash
gh api repos/goat-it-labs/<repo>/rulesets --jq '.[] | "\(.id) \(.name)"'
gh api -X PUT repos/goat-it-labs/<repo>/rulesets/<id> --input rulesets/main.json
```

Required status checks differ between repositories, so they are not part of the shared file. Keep them in a separate ruleset in each repository.
