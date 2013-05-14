## Deployments    
- `/rest/deployments - [GET]`    
returns list of deployment ids (optionally some dto that includes more info about it like what we display on UI)    
- `/rest/deployment/{deploymentId} - [GET]`    
details about given deployment, like number of process, rules, etc    
- `/rest/deployment - [POST]`    
deploys new deployment unit given as part of POST body - GAV    
- `/rest/deployment/{deploymentId} - [DELETE]`    
undeploys given deployment    

## Processes    
/rest/{deploymentId}/processes - [GET] - returns list of process definition ids    
/rest/{deploymentId}/process/{processDefId} - [POST] - starts new process instance of given process definition id - POST body should contain parameters if any    
/rest/{deploymentId}/process/instances - [GET] - returns list of process instance ids that are known to the engine - from history log - by default only active but other statuses can be controlled by query parameters    
/rest/{deploymentId}/process/instance/{processInstanceId} - [GET] - returns details about given process instance id    
/rest/{deploymentId}/process/instance/{processInstanceId}/variables - [GET] - returns list of variables for given process instance    
/rest/{deploymentId}/process/instance/{processInstanceId}/variable/{variable-name} - [GET] - returns variable for given process instance with given variable name    
/rest/{deploymentId}/process/instance/{processInstanceId}/variable/{variable-name} - [POST] - sets variable for given process instance with given variable name and value give in POST body    
/rest/{deploymentId}/process/instance/{processInstanceId}/variable/{variable-name} - [DELETE] - removes variable from given process instance with given name    
/rest/{deploymentId}/process/instance/{processInstanceId}/signal/{signal-name} - [POST] - signals (create a signal in REST terminology ;)) given process instance with given signal name and optional event object given as POST body    
/rest/{deploymentId}/process/signal/{signal-name} - [POST] - signals (create a signal in REST terminology ;)) for all runtimes in deployment with given signal name and optional event object given as POST body - this could be tricky in advanced strategies like process instance but doable I think    
/rest/{deploymentId}/process/instance/{processInstanceId} - [DELETE] - aborts given process instance    
/rest/{deploymentId}/process/instance/{processInstanceId}/workitems - [GET] - returns list of active work item ids    
/rest/{deploymentId}/process/instance/{processInstanceId}/workitem/{workitemId} - [POST] - complete work item with given id and result given as POST body    
/rest/{deploymentId}/process/instance/{processInstanceId}/workitem/{workitemId} - [DELETE] - aborts work item with given id    

## Tasks
/rest/{deploymentId}/task/instances - [GET] - list all tasks available for given user - user is taken from authentication context and additional parameters (like paging etc) can be given as query parameters    
/rest/{deploymentId}/task/instance/process/{processInstanceId} - [GET] - returns list of tasks for given process instance id    
/rest/{deploymentId}/task/instance/workitem/{workItemId} - [GET] - returns task for given work item id    
/rest/{deploymentId}/task/instance - [POST] - create new task instance - like quick task in console not connected with process instance    
/rest/{deploymentId}/task/instance/{taskId} - [GET] - returns task details for given task id    
/rest/{deploymentId}/task/instance/{taskId}/claim - [POST] - claims the given task by the currently logged in user    
/rest/{deploymentId}/task/instance/{taskId}/release - [POST] - releases given task by currently logged in user    
/rest/{deploymentId}/task/instance/{taskId}/start - [POST]    
/rest/{deploymentId}/task/instance/{taskId}/stop - [POST]    
/rest/{deploymentId}/task/instance/{taskId}/complete - [POST] - completes given task by currently logged in user with results given as part of POST body    
/rest/{deploymentId}/task/instance/{taskId}/abort - [POST]    
/rest/{deploymentId}/task/instance/{taskId}/skip - [POST]    
/rest/{deploymentId}/task/instance/{taskId}/exit - [POST]    
/rest/{deploymentId}/task/instance/{taskId}/fail - [POST]    
.... other life cycle methods
/rest/{deploymentId}/task/instances/potentialOwners?potOwner=... - [GET] - get tasks by potential owners    
/rest/{deploymentId}/task/instances/businessAdmins?admin=.... - [GET] - get tasks by business admins    
/rest/{deploymentId}/task/instances/owner?owner= .... - [GET] - get tasks owned by given owners    
every query method would accept set of query params that would do:    
- paging support    
- language selection    
- status selection    
... more methods from task service such as add comment, add attachment, I guess we should have a way to get the task form but might not be a direct need for it.    


## Runtime (optional if we at all need it as REST API)    
/rest/{deploymentId}/runtime/listeners - [GET] - returns listeners registered on given runtime manager for deployment id    
/rest/{deploymentId}/runtime/listener/{listernname} - [POST] - registers new listener where listername is the FQCN    
/rest/{deploymentId}/runtime/handlers - [GET] - returns all work item handlers registered on given runtime    
/rest/{deploymentId}/runtime/handler/{workitemname} - [POST] - registers work item handler on given runtime under workitemname and FQCN is given as POST body    