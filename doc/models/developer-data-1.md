
# Developer Data 1

coin developer data

## Structure

`DeveloperData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Forks` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository forks | Double getForks() | setForks(Double forks) |
| `Stars` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository stars | Double getStars() | setStars(Double stars) |
| `Subscribers` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository subscribers | Double getSubscribers() | setSubscribers(Double subscribers) |
| `TotalIssues` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository total issues | Double getTotalIssues() | setTotalIssues(Double totalIssues) |
| `ClosedIssues` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository closed issues | Double getClosedIssues() | setClosedIssues(Double closedIssues) |
| `PullRequestsMerged` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository pull requests merged | Double getPullRequestsMerged() | setPullRequestsMerged(Double pullRequestsMerged) |
| `PullRequestContributors` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository pull request contributors | Double getPullRequestContributors() | setPullRequestContributors(Double pullRequestContributors) |
| `CodeAdditionsDeletions4Weeks` | [`CodeAdditionsDeletions4Weeks1`](../../doc/models/code-additions-deletions-4-weeks-1.md) | Optional | coin code additions deletions 4 weeks | CodeAdditionsDeletions4Weeks1 getCodeAdditionsDeletions4Weeks() | setCodeAdditionsDeletions4Weeks(CodeAdditionsDeletions4Weeks1 codeAdditionsDeletions4Weeks) |
| `CommitCount4Weeks` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin commit count 4 weeks | Double getCommitCount4Weeks() | setCommitCount4Weeks(Double commitCount4Weeks) |

## Example (as JSON)

```json
{
  "forks": 21.78,
  "stars": 218.28,
  "subscribers": 3.34,
  "total_issues": 154.5,
  "closed_issues": 205.54
}
```

