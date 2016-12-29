## [[Back to Api Contents page|Api]]

## GET :: `/repos/{org_id}`
```
{
  message: 'Retrieving repos for organisation: {org_id}',
  payload: [
    {
      name: <name>,
      open_issues_count: <open_issues_count>,
      last_update: <updated_at>,
      repo_url: <url>,
    }, ...
  ]
}
```