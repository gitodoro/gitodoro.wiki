## GET :: `/orgs` (without cookie)
-- Attempts to get all organisations --
```
{
  statusCode: 401,
  message: 'No valid cookie present'
  payload: {}
}
```

## GET :: `/orgs` (with valid cookie)
```
{
  statusCode: 200,
  message: 'Retrieving organisations',
  payload: {
    <organisation_id>: {
      name: <login>,
      owner_id: <owner_id>
      image: <avatar_url>,
      owner_url: <url>
    }, ...
  }
}
```

## GET :: `/repos` (without cookie)
-- Attempts to get all repos -- 
```
{
  statusCode: 401,
  message: 'No valid cookie present'
  payload: {}
}
```

##GET :: `/repos` (with valid cookie)
-- Gets a list of all repos --
Based on: `curl https://api.github.com/users/shouston3/repos`
```
{
  statusCode: 200,
  message: 'Retrieving repositories',
  payload: {
    <repo_id>: {
      owner: {
        name: <login>,
        owner_id: <owner_id>
        image: <avatar_url>,
        owner_url: <url>
      },
      name: <name>,
      open_issues_count: <open_issues_count>,
      last_update: <updated_at>,
      repo_url: <url>
    }, ...
  }
}
```

## GET :: `/repos/{repo_id}` (If cookie is invalid, will give the same response as `/repos` - same for subsequent requests)
-- Gets more specific information about a specific repo --
Based on: `curl https://api.github.com/repos/gitodoro/gitodoro` and `curl https://api.github.com/repos/gitodoro/gitodoro/issues`
```
{
  statusCode: 200,
  message: 'Retrieving repository {repo_id}',
  payload: {
    id: <id>
    owner: {
      name: <login>,
      id: <id>
      image: <avatar_url>,
      owner_url: <url>
    },
    name: <name>,
    open_issues_count: <open_issues_count>,
    last_update: <updated_at>,
    repo_url: <url>,
    issues: {
      issue_id: {
        issue_title: <issue_title>,
        issue_labels: [
          {
            label_name: <label_name>,
            label_color: <label_color>
          }, ...
        ]
      }, ...
    }
  }
}
```

## POST :: `/repos/{repo_id}/{issue_id}/start`
-- Starts an issue (Assigns it and adds the in progress label) --
```
{
  statusCode: 200,
  message: 'Issue {issue_id} started',
  payload: {}
}
```

## POST :: `/repos/{repo_id}/{issue_id}/stop`
-- Stops working on an issue (Removes the in progress label and doesn't assign it) --
```
{
  statusCode: 200,
  message: 'Issue {issue_id} stopped',
  payload: {}
}
```
