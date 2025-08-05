
# Developer Data

coin developer data

## Structure

`DeveloperData`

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
| `CodeAdditionsDeletions4Weeks` | [`CodeAdditionsDeletions4Weeks`](../../doc/models/code-additions-deletions-4-weeks.md) | Optional | coin code additions and deletions in 4 weeks | CodeAdditionsDeletions4Weeks getCodeAdditionsDeletions4Weeks() | setCodeAdditionsDeletions4Weeks(CodeAdditionsDeletions4Weeks codeAdditionsDeletions4Weeks) |
| `CommitCount4Weeks` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin repository commit count in 4 weeks | Double getCommitCount4Weeks() | setCommitCount4Weeks(Double commitCount4Weeks) |
| `Last4WeeksCommitActivitySeries` | [`List<Double>`](../../doc/models/precision-enum.md) | Optional | coin repository last 4 weeks commit activity series | List<Double> getLast4WeeksCommitActivitySeries() | setLast4WeeksCommitActivitySeries(List<Double> last4WeeksCommitActivitySeries) |

## Example (as JSON)

```json
{
  "forks": 255.02,
  "stars": 197.48,
  "subscribers": 238.54,
  "total_issues": 133.7,
  "closed_issues": 184.74
}
```

