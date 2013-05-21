
    http://server.address:port/{application-id}/rest/
       runtime
          {id: [a-zA-Z0-9-:\\.]+}")       // deploymentId
              execute                     * execute the given command [POST] 
              process
                  {id: [a-zA-Z0-9-:\\.]+}
                      start               * start process [POST] (accepts query map params)
                  instance
                      {id: [0-9]+}        * process instance details [GET]
                           start          * start process instance [POST]
                           signal         * signal event [POST] (accepts query map params)
                           abort          * abort process instance [POST]
              signal                      
                  {id: [a-zA-Z0-9-]+}     * signal event [POST] (accepts query map params)
              workitem
                  {id: [0-9]+}
                      complete            * complete work item [POST] (accepts query map params)
                      abort               * abort work item [POST]
      
       task
           query                           * query tasks TaskSummary returned) [GET] 
           execute                         * execute the given (task) command [POST] 
           {id: \\d+}                      * return (jaxb) task [GET]
               activate                    * activate task (taskId as query param.. )
               claim                       * claim task [POST]
               // etc.. (see below)

## Additional explanations

- Excute: 

works on all commands, regardless of where (runtime/task) it's called

- query param object formats    
    - string, long, int

- query map params

- task opers supported

    - "activate", "claim", "claimnextavailable", "complete", "delegate", "exit", "fail", "forward", "release", "resume", "skip", "start", "stop", "suspend", "nominate"

- identity (auth) for task opers

