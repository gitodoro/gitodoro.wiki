## GET :: `/orgs` (without cookie)
-- Attempts to get all organisations --
```
{
  message: 'No valid cookie present'
  payload: {}
}
```

## GET :: `/orgs` (with valid cookie)
```
{
  message: 'Retrieving organisations',
  payload: [
    { 
      id: <organisation_id>,
      name: <login>,
      image: <avatar_url>
    }, ...
  ]
}
```
## GET :: `/orgs/{org_id}`
-- Gets repos for a specific organisation --
```
{
  message: 'Retrieving organisation {org_id}',
  payload: [
    {
      id: <id>
      owner: {
        name: <login>,
        id: <id>
        image: <avatar_url>,
        owner_url: <url>
      },
      name: <name>,
      last_update: <updated_at>,
      repo_url: <url>,
    }, ...
  ]
}
```

## GET :: `/repos` (without cookie)
-- Attempts to get all repos -- 
```
{
  message: 'No valid cookie present'
  payload: {}
}
```

##GET :: `/repos` (with valid cookie)
-- Gets a list of all repos --
Based on: `curl https://api.github.com/users/shouston3/repos`
```
{
  message: 'Retrieving repositories',
  payload: [
    {
      id: <reop_id>,
      organisation: {
        id: <organisation_id>,
        name: <login>,
        image: <avatar_url>
      },
      name: <name>,
      open_issues_count: <open_issues_count>,
      last_update: <updated_at>,
      repo_url: <url>
    }, ...
  ]
}
```

## GET :: `/repos/{repo_id}` (If cookie is invalid, will give the same response as `/repos` - same for subsequent requests)
-- Gets more specific information about a specific repo --
Based on: `curl https://api.github.com/repos/gitodoro/gitodoro` and `curl https://api.github.com/repos/gitodoro/gitodoro/issues`
```
{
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
    issues: [
      {
        issue_id: <issue_id>,
        issue_title: <issue_title>,
        issue_labels: [
          {
            label_name: <label_name>,
            label_color: <label_color>
          }, ...
        ]
      }, ...
    ]
  }
}
```

## POST :: `/issue/{issue_id}/start`
-- Starts an issue (Assigns it and adds the in progress label) --
```
{
  message: 'Issue {issue_id} started',
  payload: {}
}
```

## POST :: `/issue/{issue_id}/stop`
-- Stops working on an issue (Removes the in progress label and doesn't assign it) --
```
{
  message: 'Issue {issue_id} stopped',
  payload: {}
}
```
