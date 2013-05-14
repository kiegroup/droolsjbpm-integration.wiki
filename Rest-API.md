    http://server.address:port/{application-id}/rest/
       runtime
          {id: [a-zA-Z0-9-]+}             // deploymentId
              process
                  {id: [a-zA-Z0-9-]+}
                      start               * start process [POST]
                  instance
                      {id: \\d}           * process instance details [GET]
                           signal         * signal event [POST]
                           abort          * abort process instance [POST]
              signal                      
                  {id: [a-zA-Z0-9-]+}     * signal event [POST]
              workitem
                  {id: \\d}
                      complete            * complete work item [POST]
                      abort               * abort work item [POST]
              execute                     * execute the given command [POST]
      
       task                            * task query, params as url parameters [GET]
           {id: \\d+}                  * task details [GET]
               activate                    * activate task (taskId as query param.. )
               claim                       * claim task [POST]
               // etc..
               execute                     * execute the given command [POST]