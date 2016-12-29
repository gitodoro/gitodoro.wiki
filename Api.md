[[`GET/POST - /{endpoint}`|cookie]] :: without a valid cookie

`GET - /orgs` :: gets all organisations of authenticated user

`GET - /repos/{org_id}` :: gets all repos of an organisation

`GET - /issues/{repo_id}` :: gets all issues of an organisation

`POST- /issue/{issue_id}/start` :: adds in-progress label

`POST- /issue/{issue_id}/stop` :: removes in-progress label