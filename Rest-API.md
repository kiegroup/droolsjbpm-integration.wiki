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
