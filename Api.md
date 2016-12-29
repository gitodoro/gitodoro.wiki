`GET/POST - /{endpoint}` :: without a valid cookie

`GET - /orgs` :: gets all organisations of authenticated user

`GET - /repos/{org_id}` :: gets all repos of an organisation

`GET - /issues/{repo_id}` :: gets all issues of an organisation

`POST- /issue/{issue_id}/start` :: adds in-progress label

`POST- /issue/{issue_id}/stop` :: removes in-progress label

----

## GET :: `/orgs` or `/repos` or `/issues`... (without valid cookie)
```
{
  message: 'No valid cookie present'
  payload: {}
}
```

## GET :: `/orgs`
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

## GET :: `/issues/{repo_id}`
Based on: `curl https://api.github.com/repos/gitodoro/gitodoro` and `curl https://api.github.com/repos/gitodoro/gitodoro/issues`
```
{
  message: 'Retrieving issues for repo: {repo_id}',
  payload: [
    {
      issue_id: <issue_id>,
      issue_title: <issue_title>,
      issue_labels: [
        {
          label_name: <label_name>,
          label_color: <label_color>
        }, ...
      ],
      issue_assignees: [
        {
          name: <name>,
          image: <avatar_url>
        }, ...
      ]
    }, ...
  ]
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
