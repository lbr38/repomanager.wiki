(WIP)



## Installation

1. Clone the git project: 
```
git clone https://github.com/lbr38/repomanager.git /tmp/repomanager
```

2. Execute installation wizard and follow instructions:
```
/tmp/repomanager/repomanager -i
```

**Note**: it is highly recommended to generate a GPG key when asking as there is actually no way to do it later.

3. Use a web browser to connect and complete the installation using the provided credentials.

## Operations on repositories

### Create a mirror repo

From the REPOS tab:

1. You must first add one or more source repos to mirror from. Check the [Manage sources repositories](https://github.com/lbr38/repomanager/wiki/Documentation#manage-sources-repositories) section.
2. Use the **Create a new repo** button to show the **Create repo** panel.
3. Select **mirror** as the repo type then complete all the required fields
4. Confirm and execute

(insert gif)

Notes:

- Custom repo name is optionnal, if none is specified then the mirror repo will have the same name as the source repo (e.g source repo is named 'nginx' then the mirror repo will be named 'nginx').

### Create a local repo

From the REPOS tab:

1. Use the **Create a new repo** button to show the **Create repo** panel.
2. Select **local** as the repo type then complete all the required fields
3. Execute

(insert gif)

Notes:

- Custom repo name is optionnal, if none is specified then the mirror repo will have the same name as the source repo (e.g source repo is named 'nginx' then the mirror repo will be named 'nginx').
- Local repo are always empty when created, you must then add you own .rpm or .deb packages by uploading them from the **Browse** page. (insert link)

### Update an existing mirror repo

From the REPOS tab:



Notes:

- Only mirror repo can be updated.







### Point an environment
### Duplicate a repo
### Delete a repo snapshot
### Upload and delete package in a repo
### Rebuild a repo metadata

## Planned tasks

### Enable planifications
### Create a new planned task
### Delete a planned task

## Manage repositories environments

### Understand environment concept
### Create an environment
### Delete an environnement

## Manage sources repositories

### Add a new source repo
### Delete a source repo

## Manage groups

### Create a group of repos
### Delete a group

## Manage hosts and profiles

### Enable hosts management
### Enable profiles management
### Register a new host
### Delete a host

## Statistics & metrics

### Enable statistics
### Visualize repo statistics

## Operations log and history

### Visualize operations and planifications log

## Settings

### Main configuration
### Repositories configuration
### Web configuration
### Manage users
### Update repomanager

## Tips

### Set permissions on repomanager directories and files

## Errors

### Error logs
