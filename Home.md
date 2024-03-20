# Pipelines - Info

**Workflow:** Automated process made up of several jobs that are carried out when triggered by events. Workflows are defined in YAML files and stored in a .githubworkflows directory in the repository.

**Events:** Events are defined triggers that start a workflow, such as creating a branch, opening a pull request, or commenting on an issue.

**Jobs:** Jobs are tasks that are executed in a workflow when an event is triggered. A workflow can have multiple jobs running in parallel. 

**Actions:** Actions are used to perform complex tasks that you may import into workflows, such as sending a notification email. You can build your own actions or reuse open-source actions available on the GitHub marketplace.

**Runner:** A runner is a series of tasks that are executed in a workflow when triggered by an event. Each runner is responsible for executing a single job.