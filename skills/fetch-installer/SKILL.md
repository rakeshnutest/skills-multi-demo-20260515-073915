# Fetch & Install Skills

name: fetch-install-skill
backend: skill-hub-controller
tools:
  - repo_scan
  - install_relevant_skills
  - reconcile_repo

## Purpose

This skill fetches a Git repository, discovers `SKILL.md` files, and installs/reconciles only the relevant skills into the runtime.

## Tool contracts

### repo_scan
Input:
- repoUrl (string)
- namespace (string)
- branchOrCommit (string, optional)

Output:
- discoveredSkills[]
- discoveredTools[]
- scanSummary

### install_relevant_skills
Input:
- repoUrl (string)
- namespace (string)
- selectedSkillIds[] (optional)
- targetUsers[] (optional)

Output:
- installed[]
- skipped[]
- failed[]

### reconcile_repo
Input:
- repoUrl (string)
- namespace (string)
- mode (dry-run|apply)

Output:
- plan
- applyStatus
- policyPushStatus
