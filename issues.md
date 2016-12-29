## [[Back to Api Contents page|Api]]

## GET :: `/issues/:org_name/:repo_name`
Based on: `curl https://api.github.com/repos/gitodoro/gitodoro` and `curl https://api.github.com/repos/gitodoro/gitodoro/issues`
```
{
  message: 'Retrieving issues for repo: {repo_id}',
  payload: [
    {
      id: <issue_id>,
      title: <issue_title>,
      labels: [
        {
          name: <label_name>,
          color: <label_color>
        }, ...
      ],
      assignees: [
        {
          name: <name>,
          image: <avatar_url>
        }, ...
      ]
    }, ...
  ]
}
```