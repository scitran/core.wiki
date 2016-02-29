### Groups
[[GET /groups | Group Endpoints]]

[[GET /projects/groups | Group Endpoints]]

[[POST /groups | Group Endpoints]]

[[PUT /groups/{group_id} | Group Endpoints]]

[[GET /groups/{group_id} | Group Endpoints]]

[[DELETE /groups{group_id} | Group Endpoints]]

[[GET /groups/{group_id}/projects | Group Endpoints]]

[[GET /groups/{group_id}/sessions | Group Endpoints]]

### Users
### Projects
### Sessions
### Acquisitions
### Collections
[[GET /curators | Collection Endpoints]]
### Roles and Permissions
### Files
### Notes
### Tags

[[GET /{container_type}/{container_id}| Tag Endpoints]]<br>
the list of tags is included in the payload (key tags)

[[POST /{container_type}/{container_id}/tags| Tag Endpoints]]<br>
body: {"value": \<new_tag\> }<br>
create a tag

[[PUT /{container_type}/{container_id}/tags/{old_tag}| Tag Endpoints]]<br>
body: {"value": \<new_tag\>}<br>
update a tag

[[DELETE /{container_type}/{container_id}/tags/{tag}| Tag Endpoints]]<br>
delete a tag

### Metadata
### Jobs
### Miscellaneous
[[GET /download|Download Endpoint]]

[[POST /reaper|Reaper Endpoint]]

[[GET /sites|Sites Endpoint]]