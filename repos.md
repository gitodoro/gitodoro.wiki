## [[Back to Api Contents page|Api]]

## GET :: `/repos/{org_name}`
```
{
  message: 'Retrieving repos for organisation: {org_name}',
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