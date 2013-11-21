# Table of Contents

 - [Introduction](Rest-Deployment-API#introduction)
 - [URL layout](Rest-Deployment-API#url-layout)
 - [Additional documentation](Rest-Deployment-API#additional-explanation)
   - [String parameter constraints](Rest-Deployment-API#string-parameter-constraints)

## Introduction

This page is meant to be the following: 

- A plan and "sketch" of the deployment REST API
  - For myself, since documenting functionality beforehand often exposes issues I would have
    otherwise overlooked
  - For "beta" users and other developers who can give me feedback based on this
- Initial documentation for these services

The idea behind the Deployment REST API is that it will allow users of the jBPM console 
and the KIE workbench (as well as products based on these applications) to manage deployments. 

#### What is a deployment? 

Starting with KIE (Drools/jBPM) 6.x, we have `KieModule`'s. When we refer to `KieModule`'s in 
the 'physical' (or 'file') sense, then we're actually talking about a jar. Often this jar has been
(appropriately) added to a maven repository based on the GAV id of the jar which is also used as the 
id of the `KieModule` itself. 

(See [this](https://hudson.jboss.org/hudson/view/Drools%20jBPM/job/droolsjbpm-knowledge/lastSuccessfulBuild/artifact/kie-docs/drools-docs/target/docbook/publish/en-US/html/DroolsReleaseNotesChapter.html#d0e461)
and the sections below it in the new Drools documentation).

These `KieModule` jars contain: 

- at least 1 process or rule definition
- 0 or more (Java) class files
- a kmodule.xml file 

In the documentation below, I will be using the word "deployment" to refer to a `KieModule` jar 
that has been deployed: this means that the jar has been read in and the content of the jar
is then accessible via operations on the `KieSession` into which it has been loaded. 

#### Remote Deployment API scope

1. The Deployment API will only be accessible via various REST calls. 

2. At the moment, there are thus no plans to make this available via the JMS API.

3. The Deployment API will cover the following operations: 
  - Deploying a `KieModule`
    - This means that a `KieModule` that has *already* been added to the repository will be loaded. 
  - Undeploying a `KieModule`
    - This means that the 'activated' deployment (`KieModule`) will be 'de-activated' and that no
      operations involving any content in the `KieModule` jar will succeed anymore. 
  - Listing the id's of all available deployments
  - Retrieving information on a deployed Kiemodule (deployment). 
    - Such as: the runtime strategy being used, the name of the associated `KBase`, 
      the name of the associated `KieSession`

4. Depending on the time available, the API will also include the following operation:
  - Retrieving the content of a deployed Kiemodule (deployment). 
     - Such as: the process (.bpmn) file in the deployment, the `kmodule.xml` file, the `pom.xml`
       file
     - In short, all content of the jar, in a browseable fashion

5. The Deployment API will **not** cover the following: 
  - Uploading or adding a `KieModule` jar to the (maven) repository. 
  - Deleting or removing a `KieModule` jar from the (maven) repository. 
  - Any other maintainance operation involving the repository. 
  - Any operations involving users or rights with regards to the deployment or repository. 
  
  All of the above operations are operations which belong in the `drools-wb-rest` project. See
  [the documentation on Workbench REST
  integration](https://hudson.jboss.org/hudson/view/Drools%20jBPM/job/droolsjbpm-knowledge/lastSuccessfulBuild/artifact/kie-docs/drools-docs/target/docbook/publish/en-US/html/wb.WorkbenchIntegration.html)
  for more info. 

6. Depending on time and how quickly the important features are finished, I'm thinking about adding
an REST operation to the `drools-wb-rest` project that would allow users to upload and thus 
directly add a `KieModule` jar to the repository. Again, this operation would be a secondary
priority after implementing and testing the operations described in `3.`.

## URL layout

The following schema lays out the REST API

    http://server.address:port/{application-id}/rest/
      deployment                 * [GET] lists available deployments
        {deploymentId: [\\S]+}   * [GET] returns (configuration) info about an (active) deployment
          undeploy               * [POST] undeploy (takes query parameters for additional configuration)
          deploy                 * [POST] deploy (takes query parameters for additional configuration)
          content                * [GET] lists content (of deployment jar)
            {path: .*\\/}          * [GET] lists content of a directory in the jar
              {file: [^\s\\/]+}     * [GET] Retrieves the content of a file in the jar

## Additional information

#### deploymentId syntax

A deploymentId should conform to the following syntax: 

{groupId}:{artifactId}:{version}(:{kbaseName})(:{ksessionName})

Where:
- groupId, artifactId, version, kbaseName and ksessionName conform to JLS, 3.8, Identifiers.
- groupId, artifactId and version are required
- kbaseName and ksessionName are optional parts
- The regular expression with regards to the deploymentId is the following

    (\J\j*:){2,2}\J\j*(:(\J\j*)?(:(\J\j*)?)?)?

where \J conforms to `Character.isJavaIdentifierStart(..)` and \j conforms to
`Character.isJavaIdentifierPart(..)`. For example, the following strings would be acceptable, 
and interpreted as indicated:

    Group:Artifact:Version
    Group:Artifact:Version:Kbase
    Group:Artifact:Version:Kbase:Ksession
    Group:Artifact:Version::Ksession
    Group:Artifact:Version::

The following strings are not acceptable: 

- Missing artifact part

    Group::Version

- Missing version part

    Group:Artifact::Kbase

- Too many colons

    Group:Artifact:Version:::

