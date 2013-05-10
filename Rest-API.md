
## Basic Structure

    http://server.address/
      {id: [a-zA-Z0-9-]+}                 // domain [DomainResource]
          session                         // ksession [KnowledgeSessionResource]
              id/{id: [a-zA-Z0-9-]+}      // long: ksession id, string: correlation
                  startProcess            * start process (return inst num, self)
                  (etc..)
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
                  activate                * activate task
                  claim                   * claim task
                  // etc.. 
