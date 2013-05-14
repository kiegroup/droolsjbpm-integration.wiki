## Basic Structure

    http://server.address/
      {id: [a-zA-Z0-9-]+}                 // domain [DomainResource]
          session                         // ksession 
              startProcess                * start process (return inst num, self)
              signalEvent                 * signal event
              completeWorkItem            * complete work item
              abortWorkItem               * abort work item
              registerWorkItemHandler     * register wih class
              procInst                   
                  {id: \\d+}              * get info
                      abort               * abort process instance
                      signalEvent         * signal event on process instance
      
          task                            // task
              {id: \\d+}                  // task id 
              activate                    * activate task (taskId as query param.. )
              claim                       * claim task
              // etc.. 



    http://server.address:port/{application-id}/rest/
      {id: [a-zA-Z0-9-]+}                 // domain [DomainResource]
          session                         // ksession 
              process
                  {id: \\d}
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
      
          task                            // task
              {id: \\d+}                  * task details [GET]
                  activate                    * activate task (taskId as query param.. )
                  claim                       * claim task [POST]
                  // etc..
                  query                       * get tasks as (various queries based on params) [GET]
                  execute                     * execute the given command [POST]
