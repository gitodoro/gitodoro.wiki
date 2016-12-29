## [[Back to Api Contents page|Api]]

## POST :: `/issue/{issue_id}/stop`
-- Stops working on an issue (Removes the in progress label and doesn't assign it) --
```
{
  message: 'Issue {issue_id} stopped',
  payload: {}
}
```