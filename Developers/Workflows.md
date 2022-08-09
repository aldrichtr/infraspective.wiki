---
project: infraspective
tags:
  - dev
  - build
---

# Development workflows

There are a lot of contexts that use the word "workflow" but here I am trying to
describe the different processes related to developing the module and its
related components.  For example, 'build' is a workflow.  It is a process that
takes the source files, configuration items, and resources and ultimately
creates a single nuget package file of the module.  However, the build should
also update the version information, package the documentation, etc.  So in this
document I am going to try to codify what 'build' means and any other workflow.

By doing that, I should be able to document all of the `Invoke-Build` tasks that
are or need to be defined in the project.

## Naming convention

- Workflows should be one word, Capitalized
- Supporting tasks should be one or more words , snake_cased (lower case
  connected by '_')

## Help

As a new developer to the project, or to refresh / remind an existing developer,
print a list of all the tasks in a hierarchical structure and provide a "start
here" reference.

```yaml
workflow:
  Help:
    - name: Help
    - synopsis: Write helpful output
    tasks:
      - write_greeting
      - write_help_links
      - write_task_hierarchy
```

## Clean

Remove any dynamically created files, folders and resources

- remove out/*
- remove stage/*

## Configure

Ensure the environment is ready to support the other tasks and workflows

```yaml
workflow:
  Configure:
    - name: Configure
    - synopsis: Set up the folders, files and environment for the other tasks
    tasks:
      - set_config_project_path
      - create_required_paths
```

## Test

Run the default Pester tests on the current source files

## Stage

Create the files, folders and resources that make up the nuget package

- make_staging_module
- make_staging_manifest
- stage_external_help
- update_changelog

## Package

Create the nuget package from the staged resources

## Release

Create a versioned release of the module and resources

- Stage
- bump_version
- create_release_pr
- create_release_notes

## Install

Install the module to the current system

## Uninstall

Remove the module from the current system
