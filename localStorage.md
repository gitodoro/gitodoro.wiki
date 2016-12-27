Key value pairs:

* view: 'orgs'(default)/'repos'/'issues'/'timer'
* org: org_id
* repo: repo_id
* issue: issue_id
* timer: timer_start_time (0 if timer is stopped)
* lapsed_time: timer_lapsed_time (0 if timer has not yet been stopped and then started)

All will be accessible via `localStorage.getItem`

All will be able to be set via `localStorage.setItem`