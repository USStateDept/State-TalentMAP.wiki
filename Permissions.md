# Permissions

## Groups

This application is still in development, as such, group names and permission structures are subject to change and are not final

|Group Name | Description | Permitted Actions |
|-----------|------------|-------------------|
|superuser | (Dev-2/RC-1 only) Superuser account | All actions |
|bidcycle_admin | The administrator for all bidcycles |	Create and Edit BidCycles; Add and remove positions from bidcycles |
|feedback_editors | Users who can access the administrative portion of the feedback mechanism | View, Delete, and export user feedback |
|glossary_editors | Users who can access the glossary editing features | View, Create, and Edit glossary items |
|bureau_ao | Users who have been defined as a bureau ao | No special permissions - this role comes with a specific bureau role |
|bureau_ao_XXXXXX | Bureau AO for Bureau with org code XXXXXX | Can specify permissions owned by the bureau as service needs, add users as post_editors |
|post_editors_XXX | User with permission to edit post with database id XXX | Can edit capsule descriptions for positions located at post with id XXX |

## Delegating Permissions		
To grant a user permissions, the user must be in an appropriate permission group themselves; generally, `superuser` or `bureau_ao`. Then, they can access the API's permissions endpoints to manage permissions		
Addiontally, with Dev-2/RC-1; users with physical access to the application server can run the management command `create_rc1_superuser <EMAIL>` to give the user with the specified email address `superuser` permissions		
		
|Method	| Endpoint |	Description |
|-------|----------|----------------|
|GET |	/api/v1/permission/group/ |	List all available permission groups |
|GET |	/api/v1/permission/group/{id}/ |	Return specified group details (such as name, description, included permissions) |
|GET |	/api/v1/permission/group/{id}/user/{user_id}/ |	Check if a user_id is a member of the group specified by id |
|PUT |	/api/v1/permission/group/{id}/user/{user_id}/ |	Add user_id to the group specified by id |
|DELETE |	/api/v1/permission/group/{id}/user/{user_id}/ |	Remove user_id from the group specified by id |
|GET |	/api/v1/permission/user/{user_id}/ |	Check the permissions for user_id specified |
|GET |	/api/v1/permission/user/ |	Check the accessing user's permissions|