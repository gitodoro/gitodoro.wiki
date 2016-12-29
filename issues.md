## [[Back to Api Contents page|Api]]

## GET :: `/issues/:org_name/:repo_name`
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