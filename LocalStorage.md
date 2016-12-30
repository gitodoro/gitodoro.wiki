Key value pairs:

* view: 'orgs'(default)/'repos'/'issues'/'timer'
* org: `JSON.stringify({ img: org_img, name: org_name })`
* repo: `JSON.stringify({ name: repo_name })`
* issue: `JSON.stringify({ id: issue_id, name: issue_name, description: issue_description, ... })`
* timer: timer_start_time (0 if timer is stopped)
* lapsed_time: timer_lapsed_time (0 if timer has not yet been stopped and then started)

All will be accessible via `localStorage.getItem`

All will be able to be set via `localStorage.setItem`