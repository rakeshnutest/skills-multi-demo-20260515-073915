# Search and Pull Matching Skill

name: search-and-pull-skill
backend: skill-hub-controller
tools:
  - search_repo_skills
  - pull_matching_skill
  - install_matching_skill

## Purpose

Searches a Git repository for skills and pulls only the skills that match the user query.

## Tool contracts

### search_repo_skills
Input:
- repoUrl (string)
- query (string)
- namespace (string, optional)
- branchOrCommit (string, optional)

Output:
- matches[]:
  - skillId
  - name
  - path
  - backend
  - tools[]
- totalMatches

### pull_matching_skill
Input:
- repoUrl (string)
- skillId (string)
- branchOrCommit (string, optional)

Output:
- pulledSkill:
  - skillId
  - path
  - backend
  - tools[]
- status

### install_matching_skill
Input:
- repoUrl (string)
- skillId (string)
- namespace (string)
- targetUsers[] (optional)

Output:
- installStatus
- policyUpdateStatus
