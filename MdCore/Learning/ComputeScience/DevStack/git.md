# **Git: Distributed Version Control**

## **9.1. Introduction to Git**

**Git** is a distributed version control system (DVCS) used to track changes in source code and other files over time.

It allows developers to:

- Record project history.
- Compare changes between versions.
- Restore previous versions.
- Develop features independently.
- Maintain parallel development branches.
- Merge work from multiple developers.
- Review and audit code changes.
- Collaborate through remote repositories.
- Identify when a defect was introduced.
- Reproduce and investigate earlier project states.

### **9.1.1. Git versus GitHub**

These two terms are related but are not interchangeable.

| Git                                  | GitHub                                         |
| ------------------------------------ | ---------------------------------------------- |
| Version control software             | Git hosting and collaboration platform         |
| Runs locally                         | Primarily hosted service                       |
| Tracks commits and branches          | Hosts repositories and collaboration workflows |
| Provides merging and rebasing        | Provides pull requests and review interfaces   |
| Works without an internet connection | Generally accessed through a network           |
| Open-source software                 | Commercial service built around Git            |

Other Git hosting platforms include:

- GitLab
- Bitbucket
- Gitea
- Forgejo
- Self-hosted Git servers using SSH or HTTP.

A repository does not need GitHub to function. Git itself provides the version control system; hosting platforms provide shared infrastructure and collaboration features.

### **9.1.2. Current Git version**

Latest stable release [Release status checked November 2026.]

**Git 2.56.1**

The official Git installation page currently lists 2.56.1 as the latest release.

Git 2.56 is also covered in the GitHub engineering update, and Git security updates were published in November 2026. Keep Git updated, particularly on developer workstations, build agents, and repository servers.

Official resources:

- [Git official downloads](https://git-scm.com/downloads/?utm_source=chatgpt.com)
- [Git reference documentation](https://git-scm.com/docs/git?utm_source=chatgpt.com)
- [Pro Git book](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects?utm_source=chatgpt.com)

## **9.2. Understanding version control**

Version control is the systematic management of changes to files over time.

It answers questions such as:

- What changed?
- Who changed it?
- When was it changed?
- Why was it changed?
- What did the project look like before the change?
- Which changes belong to a particular release?
- Which version introduced a defect?
- How can work from different developers be combined?

### **9.2.1. Types of version control systems**

Historically, version control systems can be grouped into three broad categories.

**Local version control**

Maintains versions on a local machine.

A basic example is keeping numbered copies of files:

```
project-v1/
project-v2/
project-v3/
```

This is easy to understand but unsuitable for serious collaborative development.

**Centralized version control**

Uses a central server to store project history.

Examples include:

- Subversion (SVN).
- Perforce Helix Core.
- CVS.

Developers typically communicate with a central repository to synchronize work.

**Distributed version control**

Each clone contains repository history and can perform many version control operations independently.

Examples include:

- Git.
- Mercurial.

Git is distributed: a developer's local clone contains the repository's commits, branches, tags, and object database needed for local history operations.

### **9.2.2. Why distributed version control is valuable**

Imagine three developers working on a payment platform.

**Shared remote repository**

Central collaboration point

**Developer A**

Payment switch

Local clone

**Developer B**

Merchant API

Local clone

**Developer C**

Terminal service

Local clone

Each local clone can record commits, create branches, inspect history, and run tests independently.

Each developer can:

1. Clone the repository.
2. Create a separate branch.
3. Develop independently.
4. Commit changes locally.
5. Exchange changes with others.
6. Merge reviewed contributions.

Network connectivity is required for exchanging changes with a remote repository, but not for ordinary local commits or history inspection.

## **9.3. Git's fundamental architecture**

Understanding Git's architecture is more important than memorizing commands.

Git revolves around three primary local areas:

1. Working tree.
2. Staging area (index).
3. Repository (object database and references).

### **9.3.1. Working tree**

The working tree is the directory containing the project files that you are currently editing.

Example:

```
payment-platform/
├── Cargo.toml
├── src/
│   ├── main.rs
│   └── payment.rs
├── tests/
│   └── payment_test.rs
└── README.md
```

When you edit `payment.rs`, you modify the working tree.

These changes are not automatically part of the next commit.

### **9.3.2. Staging area (index)**

The staging area is where you prepare the exact changes to be included in the next commit.

Example:

```bash
git add src/payment.rs
```

This stages the current version of the file.

The staging area is important because it allows you to create focused commits even when several files have been modified.

Suppose you modify:

```
src/payment.rs
src/merchant.rs
README.md
```

You can stage only the payment change:

```bash
git add src/payment.rs
```

Then commit:

```
git commit -m "fix: validate payment amount"
```

The other changes remain unstaged.

### **9.3.3. Repository**

The repository contains Git's historical information and internal objects.

The `.git` directory commonly contains:

```
.git/
├── HEAD
├── config
├── description
├── index
├── objects/
├── refs/
└── logs/
```

The exact internal layout can vary, including repositories using packed references, worktrees, or alternative object storage layouts.

The repository stores:

- Commits.
- File-content objects.
- Directory-tree objects.
- Tags.
- Branch references.
- Configuration.
- Reflogs.
- Repository metadata.

### **9.3.4. The basic Git workflow**

**Working tree**

Edit, create, delete files

git add

**Staging area**

Select changes for the next commit

git commit

**Local repository**

Record a new commit and update the current branch

git push / git fetch

**Remote repository**

Exchange commits and references with other repositories

### **9.3.5. Understanding the three states**

| State     | Meaning                          | Common command |
| --------- | -------------------------------- | -------------- |
| Modified  | File changed in working tree     | Edit file      |
| Staged    | Change selected for next commit  | `git add`      |
| Committed | Change recorded in local history | `git commit`   |

Typical commands:

```
git status
git add .
git commit -m "feat: add merchant configuration"
```

Inspect the changes before staging:

```
git diff
```

Inspect staged changes:

```
git diff --staged
```

This distinction is critical for reviewing exactly what a commit will contain.

## **9.4. Installing and configuring Git**

### **9.4.1. Windows**

Download Git for Windows, Alternatively, using Windows Package Manager:

```
winget install --id Git.Git -e --source winget
```

Verify:

```
git --version
```

### **9.4.2. Linux**

Debian or Ubuntu:

```
sudo apt update
sudo apt install git
```

Arch Linux:

```
sudo pacman -S git
```

Verify:

```
git --version
```

### **9.4.4. Initial user configuration**

Git records author and committer identity in commits.

Configure your identity:

```
git config --global user.name "Developer Name"

git config --global user.email "developer@example.com"
```

Check configuration:

```
git config --global --list
```

Or inspect all configuration with scope information:

```
git config --list --show-origin
```

### **9.4.5. Configuration scopes**

Git supports multiple configuration scopes.

| Scope    | Command                 | Use                                      |
| -------- | ----------------------- | ---------------------------------------- |
| System   | `git config --system`   | Machine-wide                             |
| Global   | `git config --global`   | User account                             |
| Local    | `git config --local`    | Specific repository                      |
| Worktree | `git config --worktree` | Individual working tree where configured |

Repository-local configuration typically overrides global configuration for the same setting, while system configuration supplies broader defaults.

Example:

```
git config --global user.name "Developer Name"
git config --global user.email "developer@example.com"
```

Change identity for a particular repository:

```
git config user.name "Company Developer"
git config user.email "developer@company.example"
```

This is useful when personal projects and company repositories use different identities.

### **9.4.6. Useful initial configuration**

```
git config --global init.defaultBranch main

git config --global pull.ff only

git config --global fetch.prune true

git config --global push.autoSetupRemote true

git config --global core.editor "code --wait"
```

Explanation:

- `init.defaultBranch main`: Uses `main` as the default initial branch.
- `pull.ff only`: Prevents `git pull` from creating an unexpected merge commit; it succeeds only when the update can be fast-forwarded.
- `fetch.prune true`: Removes stale remote-tracking references after fetching.
- `push.autoSetupRemote true`: Automatically configures the upstream tracking branch for eligible first pushes.
- `core.editor`: Chooses the editor used by Git for messages and other operations.

These are workflow preferences, not mandatory universal settings. In particular, teams that routinely merge upstream changes may prefer a different `pull` strategy.

# **9.5. Git repositories**

A repository is the data structure Git uses to track a project's history.

### **9.5.1. Initialize a repository**

```
mkdir payment-platform
cd payment-platform

git init
```

Git creates repository metadata in `.git`.

Inspect:

```
ls -la
```

### **9.5.2. Clone an existing repository**

```
git clone https://github.com/example/payment-platform.git
```

This creates a local working directory and retrieves the repository history accessible through that remote.

Clone into a custom directory:

```
git clone \
    https://github.com/example/payment-platform.git \
    payment-service
```

Clone a specific branch:

```
git clone \
    --branch development \
    https://github.com/example/payment-platform.git
```

### **9.5.3. Bare repositories**

A bare repository contains Git repository data without a normal checked-out working tree.

Create one:

```
git init --bare payment-platform.git
```

Bare repositories are commonly used as remote repository endpoints and mirrors.

### **9.5.4. Repository layout**

A typical non-bare repository:

```
project/
├── .git/
│   ├── HEAD
│   ├── config
│   ├── index
│   ├── objects/
│   ├── refs/
│   └── logs/
│
├── src/
├── tests/
├── README.md
└── .gitignore
```

Do not manually modify internal Git files unless you understand the underlying format and have a specific reason.

Use Git commands to manage repository state.

## **9.6. Git's internal object model**

Git is a content-addressed version control system.

This means objects are identified by hashes derived from their content.

This is one of the most important concepts for understanding Git's architecture.

Git's main object types are:

1. Blob.
2. Tree.
3. Commit.
4. Tag.

The Git internals documentation describes how commits reference trees, trees reference blobs and subtrees, and tags can reference other objects.

### **9.6.1. Blob objects**

A blob stores file content.

Suppose you create a file:

```
hello.txt
```

Containing:

```
Hello Git
```

Git can calculate the object's identifier:

```
git hash-object hello.txt
```

Write it into the object database:

```
git hash-object -w hello.txt
```

The `-w` option tells Git to write the object.

A blob stores file contents, not the filename or directory location.

The same content can therefore be referenced by different filenames without requiring multiple distinct blob objects.

### **9.6.2. Tree objects**

A tree represents a directory structure.

It stores entries containing information such as:

- File mode.
- Object type.
- Object identifier.
- Filename.

Conceptually:

```
root tree
├── README.md       → blob
├── Cargo.toml      → blob
├── src/            → tree
│   ├── main.rs     → blob
│   └── payment.rs  → blob
└── tests/          → tree
    └── payment.rs  → blob
```

Trees make it possible to reconstruct directory structures from the repository object database.

### **9.6.3. Commit objects**

A commit represents a snapshot of the project and points to the relevant root tree.

A commit includes:

- Root tree identifier.
- Parent commit identifier or identifiers.
- Author information.
- Committer information.
- Timestamp information.
- Commit message.

A simplified commit:

```
tree 4f...
parent 7a...
author Developer <developer@example.com> ...
committer Developer <developer@example.com> ...

feat: add merchant management
```

A normal commit has one parent.

The first commit has no parent.

A merge commit can have two or more parents.

### **9.6.4. Tag objects**

Annotated tags are Git objects that reference another object.

They can contain:

- Target object identifier.
- Target object type.
- Tag name.
- Tagger identity.
- Date.
- Message.
- Optional cryptographic signature.

Annotated tags are particularly useful for release management.

Lightweight tags, by contrast, are simply references to objects and do not create tag objects.

### **9.6.5. Git object relationships**

**Commit object**

Metadata, parent commit(s), root tree

**Tree object**

Directory entries and object identifiers

**Blob**

File content

**Subtree**

Nested directory

A branch is not a copy of the files. It is a reference pointing to a commit, and that commit points to a snapshot.

This is why branching in Git is inexpensive and fast.

### **9.6.6. Inspecting Git objects**

Useful commands:

```
git cat-file -t <object-id>
```

Displays the object type.

```
git cat-file -p <object-id>
```

Prints the object's content in a readable form.

```
git ls-tree HEAD
```

Lists the entries in a commit's tree.

```
git rev-parse HEAD
```

Prints the current commit identifier.

```
git count-objects -v
```

Reports repository object storage statistics.

These are valuable when investigating repository internals.

### **9.6.7. Object hashing: SHA-1 and SHA-256**

Traditional Git repositories normally use SHA-1 object identifiers, usually represented as 40 hexadecimal characters.

Git also supports SHA-256 object-format repositories.

Initialize a SHA-256 repository:

```
git init --object-format=sha256
```

A SHA-256 object identifier has 64 hexadecimal characters.

However, Git's official hash-transition documentation states that SHA-256 and SHA-1 repositories currently lack direct interoperability. Do not switch an existing team's repository format without checking hosting, tooling, and client support.

Hashing and signing serve different purposes:

- Hashes identify content and help detect changes.
- Digital signatures authenticate the signer and protect the signed commit or tag against undetected modification.

# **9.7. Git's references: HEAD, branches, tags, and remote-tracking references**

Objects hold data. References make those objects convenient to identify.

A Git reference, or *ref*, is a named pointer to an object, usually a commit.

### **9.7.1. HEAD**

`HEAD` represents the current checkout position.

Normally, it is a symbolic reference to the current local branch.

For example:

```
HEAD
  |
  v
refs/heads/main
  |
  v
commit abc123
```

Inspect it:

```
git symbolic-ref HEAD
```

Show the resolved commit:

```
git rev-parse HEAD
```

### **9.7.2. Branch references**

Local branches are generally stored under:

```
refs/heads/
```

Examples:

```
refs/heads/main
refs/heads/develop
refs/heads/feature/payment-validation
```

A branch is a movable reference to a commit.

When you create a commit on a branch, its reference advances to the new commit.

### **9.7.3. Remote-tracking references**

Remote-tracking branches are references such as:

```
refs/remotes/origin/main
refs/remotes/origin/develop
```

They record the local repository's last fetched knowledge of those remote branches.

They are not the same thing as the live branches on the server.

### **9.7.4. Tag references**

Tags usually appear under:

```
refs/tags/
```

Examples:

```
refs/tags/v1.0.0
refs/tags/v1.1.0
refs/tags/v2.0.0
```

### **9.7.5. Revision expressions**

Git supports references and expressions such as:

| Expression         | Meaning                                   |
| ------------------ | ----------------------------------------- |
| `HEAD`             | Current checkout                          |
| `HEAD~1`           | First-parent parent                       |
| `HEAD~3`           | Three first-parent generations earlier    |
| `HEAD^`            | First parent                              |
| `HEAD^2`           | Second parent of a merge commit           |
| `main`             | Local main branch                         |
| `origin/main`      | Remote-tracking main                      |
| `v1.0.0`           | Tag                                       |
| `HEAD@{yesterday}` | Earlier value recorded in the HEAD reflog |

Examples:

```
git show HEAD
git show HEAD~2
git show main
git diff main..feature/payment
```

The revision syntax has subtle distinctions around parents, ranges, and reflogs. The official `gitrevisions` documentation is the authoritative reference.


## **9.8. Git's internal files and object storage**

The `.git` directory contains the repository's internal data structures.

### **9.8.1. Common internal entries**

| Entry         | Purpose                                                       |
| ------------- | ------------------------------------------------------------- |
| `HEAD`        | Current checkout reference                                    |
| `config`      | Repository-specific configuration                             |
| `index`       | Staging area                                                  |
| `objects/`    | Git object database                                           |
| `refs/`       | References                                                    |
| `logs/`       | Reference logs, including reflogs                             |
| `hooks/`      | Hook scripts                                                  |
| `packed-refs` | Packed reference storage                                      |
| `info/`       | Repository information                                        |
| `description` | Repository description, relevant to certain hosting workflows |

The exact layout is not fixed. Linked worktrees, alternates, and other repository features can modify how Git locates shared data.

### **9.8.2. Loose objects**

Git may initially store objects as individual compressed files under:

```
.git/objects/
```

Object IDs determine their directory and filename.

For a conventional object ID:

```
a1b2c3...
```

The first two hexadecimal digits form the directory name, and the remaining characters form the filename.

### **9.8.3. Packfiles**

As a repository grows, Git can compress objects into packfiles.

Typical location:

```
.git/objects/pack/
```

Common packfile components:

```
pack-<hash>.pack
pack-<hash>.idx
```

The `.pack` file stores packed objects.

The `.idx` file provides an index for locating objects inside the packfile.

Git can use delta compression, storing differences between similar objects to reduce storage requirements.


### **9.8.4. Garbage collection and repacking**

Git uses maintenance operations to optimize object storage.

Useful commands:

```
git gc
```

```
git gc --aggressive
```

```
git repack -ad
```

Do not run aggressive maintenance automatically just because a repository appears large. It can be expensive, and normal Git maintenance is generally sufficient for many repositories.

Modern Git also provides maintenance scheduling:

```
git maintenance start
```

Inspect:

```
git maintenance run
```

### **9.8.5. Object integrity**

Run:

```
git fsck
```

This checks the connectivity and validity of objects in the repository.

For deeper inspection:

```
git fsck --full --strict
```

This is useful when diagnosing suspected repository corruption.

[image](https://www.google.com/s2/favicons?domain=https://git-scm.com\&sz=32)

git-fsck Documentation



# **9.9. The staging area and file status**

The index is more than a simple list of files to commit. It represents the proposed next tree and can hold different stages of entries during conflict resolution.

### **9.9.1. Check repository status**

```
git status
```

Typical output:

```
On branch main

Changes not staged for commit:
  modified: src/payment.rs

Untracked files:
  tests/payment_test.rs
```

### **9.9.2. Stage a file**

```
git add src/payment.rs
```

### **9.9.3. Stage all changes under the current directory**

```
git add .
```

This stages additions, modifications, and deletions in the current directory and below, subject to Git's path and ignore rules.

For all tracked modifications and deletions:

```
git add -u
```

To stage every change in the working tree, including untracked files:

```
git add -A
```

Always inspect the resulting staged changes.

### **9.9.4. Interactive staging**

```
git add -p
```

This allows you to stage selected hunks of a file.

It is especially useful when a file contains unrelated changes.

### **9.9.5. Unstage a file**

Modern syntax:

```
git restore --staged src/payment.rs
```

Equivalent common older form:

```
git reset HEAD src/payment.rs
```

This does not discard the working-tree edits. It removes the selected changes from the staging area.

### **9.9.6. Inspect staged and unstaged changes**

```
git diff
```

Compares the working tree with the staging area.

```
git diff --staged
```

Compares the staging area with the current commit.

```
git diff HEAD
```

Compares the working tree with the current commit.

### **9.9.7. Stage selected changes with a clean commit**

A disciplined process:

```
git status

git diff

git add -p

git diff --staged

git commit -m "fix: validate transaction identifiers"
```

This creates a more reviewable commit than blindly staging every change.

# **9.10. Committing changes**

A commit records a snapshot of the staged project state.

### **9.10.1. Basic commit**

```
git commit -m "feat: add merchant management"
```

### **9.10.2. Commit message structure**

A useful commit message has:

- A concise subject.
- An optional explanatory body.
- Optional metadata trailers.

Example:

```
fix: reject invalid payment amounts

Validate that the transaction amount is positive
before authorization is requested.

This prevents malformed requests from entering
the transaction-processing workflow.

Refs: PAY-142
```

### **9.10.3. Commit message conventions**

Conventional Commits is a commonly used convention.

Typical categories:

| Prefix     | Meaning                                             |
| ---------- | --------------------------------------------------- |
| `feat`     | New feature                                         |
| `fix`      | Bug fix                                             |
| `docs`     | Documentation                                       |
| `style`    | Formatting or style changes                         |
| `refactor` | Code restructuring without intended behavior change |
| `perf`     | Performance improvement                             |
| `test`     | Test changes                                        |
| `build`    | Build system or dependency changes                  |
| `ci`       | CI configuration                                    |
| `chore`    | Maintenance tasks                                   |
| `revert`   | Reverting a previous commit                         |

Examples:

```
feat: add terminal heartbeat monitoring
fix: handle duplicate transaction requests
docs: update API integration guide
refactor: extract payment routing service
test: add merchant validation tests
build: upgrade Rust dependencies
```

The key objective is to make commit history understandable.

### **9.10.4. Amend the most recent commit**

```
git commit --amend
```

This creates a replacement commit with updated metadata and/or content.

Modify only the commit message:

```
git commit --amend -m "fix: validate transaction amount"
```

**Important:** Amending changes the commit identity. Avoid rewriting commits already shared with other collaborators unless the team explicitly coordinates it.

### **9.10.5. Empty commits**

Sometimes a commit without file changes is useful, such as triggering CI:

```
git commit --allow-empty -m "ci: trigger build"
```

Use this sparingly and make the purpose clear.

### **9.10.6. Author versus committer**

A Git commit records both:

- Author: person who originally wrote the change.
- Committer: person or process that created the commit object.

This distinction is relevant to cherry-picks, rebases, patches, and automated workflows.

### **9.10.7. Inspect commit history**

```
git log
```

Compact view:

```
git log --oneline
```

Graph:

```
git log --oneline --graph --decorate --all
```

Last five commits:

```
git log -5
```

Show a commit:

```
git show <commit>
```

Show only a commit's summary:

```
git show --stat <commit>
```

A useful commit history should allow reviewers and maintainers to understand how the system evolved.

# **9.11.**`.gitignore`**and repository hygiene**

A `.gitignore` file tells Git which untracked paths to ignore.

This is essential for preventing generated files, local configuration, temporary data, and build outputs from entering the repository.

### **9.11.1. Basic** `.gitignore`

```gitignore
# Operating system
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/

# Environment
.env
.env.*
!.env.example

# Logs
*.log
logs/

# Python
__pycache__/
*.py[cod]
.venv/
venv/

# Rust
target/

# Node.js
node_modules/
dist/

# Test output
coverage/

# Temporary files
*.tmp
*.bak
```

Adjust this for your actual project.

### **9.11.2. Common patterns**

| Pattern          | Meaning                                           |
| ---------------- | ------------------------------------------------- |
| `*.log`          | All files ending in `.log`                        |
| `temp/`          | Directory named `temp` at relevant matching level |
| `/build`         | Root-level build path                             |
| `!important.log` | Negates a previous ignore rule                    |
| `**/cache/`      | Cache directory at any depth                      |
| `*.local`        | Files ending in `.local`                          |

### **9.11.3. Important limitation**

`.gitignore` does not automatically stop Git from tracking a file that has already been committed or added to the index.

To stop tracking a previously committed file:

```
git rm --cached .env
```

Then commit the removal:

```
git commit -m "chore: stop tracking local environment file"
```

The local file remains on disk, but the tracked copy is removed from the next commit.

### **9.11.4. Ignore and exclude files**

Repository-specific ignore patterns can be stored in `.git/info/exclude`.

Global ignore rules can be configured:

```
git config --global core.excludesFile ~/.config/git/ignore
```

Global ignores are suitable for personal editor artifacts and operating-system files, while repository `.gitignore` should describe files the project intentionally does not track.

### **9.11.5. Diagnose why a file is ignored**

```
git check-ignore -v filename
```

This helps identify the rule responsible for ignoring a path.

### **9.11.6. Never commit secrets**

Do not commit:

- API keys.
- Passwords.
- Database credentials.
- Private keys.
- Access tokens.
- Production `.env` files.
- Sensitive customer data.
- Cardholder data.
- PIN-related data.
- Production database dumps.

Once a secret has entered Git history, removing it from the latest version is not enough. Treat the secret as exposed, revoke or rotate it, and then follow a controlled history-cleanup procedure if needed.

# **9.12. Branching**

Branching allows developers to work on separate lines of development without continuously modifying the same shared branch.

It is one of Git's most important features.

### **9.12.1. What is a branch?**

A branch is a movable reference pointing to a commit.

Suppose your repository has this history:

```
A --- B --- C
            ^
            main
```

Create a feature branch:

```
git branch feature/merchant-api
```

Now:

```
A --- B --- C
            ^
            main
            feature/merchant-api
```

The two branch names point to the same commit.

Switch to the feature branch:

```
git switch feature/merchant-api
```

Create a commit:

```
A --- B --- C --- D
            ^     ^
            main  feature/merchant-api
```

The feature branch advances, while `main` remains unchanged.

This is fundamentally different from duplicating an entire project directory. Git branches are lightweight references.

### **9.12.2. Create a branch**

```
git branch feature/payment-validation
```

This creates a branch but does not switch to it.

### **9.12.3. Create and switch**

```
git switch -c feature/payment-validation
```

Equivalent older syntax:

```
git checkout -b feature/payment-validation
```

For new work, `git switch` communicates branch switching more clearly.

### **9.12.4. List branches**

Local branches:

```
git branch
```

All local and remote-tracking branches:

```
git branch -a
```

Show last commit information:

```
git branch -v
```

### **9.12.5. Switch branches**

```
git switch main
```

Switch to another branch:

```
git switch feature/payment-validation
```

Switch back to the previous branch:

```
git switch -
```

Git usually prevents switching when doing so would overwrite conflicting uncommitted changes.

### **9.12.6. Rename a branch**

Rename the current branch:

```
git branch -m feature/payment-validation
```

Rename a specified branch:

```
git branch -m old-name new-name
```

### **9.12.7. Delete a branch**

Delete a fully merged branch:

```
git branch -d feature/payment-validation
```

Force-delete a branch:

```
git branch -D feature/payment-validation
```

The uppercase `-D` can delete a branch even when Git considers it unmerged. Use it only after verifying that the work is no longer needed.

### **9.12.8. Upstream tracking branches**

A local branch can track a remote branch.

```
git branch --set-upstream-to=origin/main main
```

Inspect tracking information:

```
git branch -vv
```

When an upstream is configured, Git can use it to determine the default source for operations such as `git pull` and the default destination for certain push operations.

### **9.12.9. Branch naming convention**

Use descriptive, consistent names.

| Prefix      | Example                          |
| ----------- | -------------------------------- |
| `feature/`  | `feature/merchant-onboarding`    |
| `bugfix/`   | `bugfix/transaction-timeout`     |
| `fix/`      | `fix/idempotency-validation`     |
| `hotfix/`   | `hotfix/payment-routing-failure` |
| `refactor/` | `refactor/database-layer`        |
| `docs/`     | `docs/api-reference`             |
| `test/`     | `test/terminal-registration`     |
| `release/`  | `release/2.1.0`                  |
| `chore/`    | `chore/update-dependencies`      |

Keep branch names concise and describe the work rather than the developer.

# **9.13. Merging**

Merging integrates changes from one branch into another.

The destination is normally the branch currently checked out.

### **9.13.1. Basic merge**

Suppose:

```
A --- B --- C          main
            \
             D --- E   feature/payment-api
```

Switch to `main`:

```
git switch main
```

Merge the feature branch:

```
git merge feature/payment-api
```

Git integrates the histories.

### **9.13.2. Fast-forward merge**

A fast-forward merge is possible when the current branch is an ancestor of the branch being merged.

Before:

```
A --- B --- C   main
            \
             D --- E   feature/payment
```

After:

```
A --- B --- C --- D --- E
                        ^
                        main
                        feature/payment
```

No additional merge commit is required. Git simply advances the target branch reference.

### **9.13.3. Three-way merge**

When branches have diverged, Git identifies their common ancestor and combines the changes from both branches.

Before:

```
       C --- D       feature
      /
A --- B --- E --- F  main
```

A successful merge may create:

```
       C --- D
      /       \
A --- B --- E --- F --- M
```

`M` is a merge commit with two parents.

The three-way merge uses:

1. Common ancestor.
2. Current branch tip.
3. Incoming branch tip.

This is the conceptual basis of Git's merge process.

### **9.13.4. No fast-forward**

You can force a merge commit:

```
git merge --no-ff feature/payment-api
```

Even if a fast-forward is possible, `--no-ff` records a separate merge commit.

This can preserve an explicit record that a feature branch was integrated.

### **9.13.5. Fast-forward only**

```
git merge --ff-only feature/payment-api
```

This allows integration only if Git can advance the branch without creating a merge commit.

It fails when a three-way merge is necessary.

### **9.13.6. Squash merge**

A squash merge combines the changes from a branch into a single staged result, which can then be committed.

```
git merge --squash feature/payment-api
git commit -m "feat: add payment API"
```

The resulting commit does not preserve the feature branch's individual commits as ancestors in the mainline history.

Benefits:

- Compact mainline history.
- One integration commit for a feature.
- Easier high-level review in some projects.

Trade-off:

\- Individual branch commits are not represented as ancestry of the squash commit.

### **9.13.7. Which merge strategy should be used?**

| Strategy                 | Main characteristic                     | Useful when                          |
| ------------------------ | --------------------------------------- | ------------------------------------ |
| Fast-forward             | Advances the branch pointer             | Simple linear update                 |
| Merge commit             | Preserves branch history                | Feature integration and traceability |
| Squash                   | Creates one combined commit             | Small features and compact history   |
| Rebase then fast-forward | Replays feature commits on updated base | Linear history                       |

Choose one strategy consistently for the team's primary branch.

# **9.14. Merge conflicts**

A merge conflict occurs when Git cannot automatically determine the correct final content.

It does not necessarily mean the changes are logically incompatible. It means Git needs help producing the final result.

### **9.14.1. Example conflict**

Suppose `main` contains:

```
fn calculate_fee(amount: i64) -> i64 {
    amount / 100
}
```

A feature branch contains:

```
fn calculate_fee(amount: i64) -> i64 {
    amount / 200
}
```

Both branches modify the same line differently.

Git cannot choose which expression is correct.

### **9.14.2. Conflict markers**

The file may contain:

```
<<<<<<< HEAD
fn calculate_fee(amount: i64) -> i64 {
    amount / 100
}
=======
fn calculate_fee(amount: i64) -> i64 {
    amount / 200
}
>>>>>>> feature/payment-fee
```

Meaning:

- `<<<<<<< HEAD`: Current branch's version.
- `=======`: Separator.
- `>>>>>>> feature/payment-fee`: Incoming branch's version.

### **9.14.3. Resolve a conflict**

First inspect:

```
git status
```

Edit the file to the correct final implementation:

```
fn calculate_fee(amount: i64) -> i64 {
    amount / 100
}
```

Or implement a different result based on the intended business behavior.

Then stage the resolved file:

```
git add src/fee.rs
```

Complete the merge:

```
git commit
```

For a merge in progress, Git may create the merge commit automatically after all conflicts are resolved with:

```
git merge --continue
```

### **9.14.4. Abort a merge**

```
git merge --abort
```

This attempts to restore the pre-merge state.

Before starting complicated merges, maintain a clean working tree and save important uncommitted work.

### **9.14.5. Conflict-resolution tools**

Inspect conflicts:

```
git diff --name-only --diff-filter=U
```

Show conflicts:

```
git diff
```

Use a configured merge tool:

```
git mergetool
```

You can configure a preferred tool in Git:

```
git config --global merge.tool vscode
```

The exact merge-tool name depends on the installed program and Git configuration.

### **9.14.6. Ours and theirs**

During a merge, Git can expose the current and incoming versions:

```
git show :2:src/payment.rs
```

```
git show :3:src/payment.rs
```

For ordinary merge conflicts, index stages generally represent:

| Stage | Meaning                |
| ----- | ---------------------- |
| 1     | Merge base             |
| 2     | Ours / current side    |
| 3     | Theirs / incoming side |

Do not blindly choose the same side for every conflict. Each file needs to be resolved according to the intended behavior.

**Important:** During a rebase, the intuitive interpretation of "ours" and "theirs" can be confusing because Git temporarily replays commits onto a different base. Inspect the actual stage content and understand which version is which.

### **9.14.7. Conflict prevention**

- Pull or fetch frequently.
- Keep feature branches reasonably short-lived.
- Avoid unrelated changes in one branch.
- Coordinate shared file ownership.
- Keep formatting changes separate from functional changes.
- Communicate interface changes.
- Add tests around shared business rules.
- Resolve conflicts as part of a deliberate review process.

# **9.15. Rebasing**

Rebasing moves or replays commits onto another base commit.

It is one of Git's most powerful tools, but requires understanding its effect on commit identity.

### **9.15.1. Basic rebase**

Before:

```
       C --- D    feature
      /
A --- B --- E --- F    main
```

Switch to the feature branch:

```
git switch feature
```

Rebase onto `main`:

```
git rebase main
```

Conceptually:

```
A --- B --- E --- F --- C' --- D'
                              ^
                              feature
```

Git replays the feature changes on top of the updated base.

The resulting commits `C'` and `D'` have new identities.

Git's official rebase documentation describes this as reapplying commits on top of another base tip.

### **9.15.2. Update a feature branch**

Common workflow:

```
git fetch origin

git switch feature/payment-api

git rebase origin/main
```

This updates the feature branch on top of the latest remote main branch without introducing a merge commit into the feature history.

### **9.15.3. Resolve rebase conflicts**

When a conflict occurs:

```
git status
```

Resolve the files, then:

```
git add src/payment.rs
git rebase --continue
```

Skip the current commit:

```
git rebase --skip
```

Abort the entire rebase:

```
git rebase --abort
```

Do not skip a commit without understanding its changes. Skipping discards that commit's patch from the rewritten series.

### **9.15.4. Interactive rebase**

Interactive rebase is used to clean up local commit history.

```
git rebase -i HEAD~4
```

Git opens a sequence of commits.

Possible actions include:

| Action   | Purpose                                               |
| -------- | ----------------------------------------------------- |
| `pick`   | Keep the commit                                       |
| `reword` | Change the commit message                             |
| `edit`   | Stop and amend the commit                             |
| `squash` | Combine with previous commit and edit message         |
| `fixup`  | Combine with previous commit, discarding this message |
| `drop`   | Remove the commit                                     |

Example:

```
pick 1a2b3c feat: create merchant model
fixup 4d5e6f fix: correct merchant field
reword 7a8b9c add merchant repository
```

This can produce a more understandable feature history.

### **9.15.5. Rebase versus merge**

| Characteristic                        | Merge                   | Rebase                                    |
| ------------------------------------- | ----------------------- | ----------------------------------------- |
| Preserves original commit ancestry    | Yes                     | Replays changes as new commits            |
| Rewrites commit identity              | No for existing commits | Yes for replayed commits                  |
| Can create a merge commit             | Yes                     | No ordinary merge commit                  |
| Suitable for published shared history | Generally               | Avoid rewriting without coordination      |
| Produces a linear feature history     | Not necessarily         | Usually                                   |
| Conflict resolution                   | During merge            | May occur while replaying several commits |

### **9.15.6. Never casually rebase shared history**

A key rule:

> Do not rewrite commits that other people may already have based their work on, unless the team explicitly coordinates the history rewrite.

Rebasing changes commit identities. Pushing rewritten shared history can disrupt other developers' branches.

If a rewritten branch must be pushed, use a safer force-push form:

```
git push --force-with-lease
```

This checks that the remote reference has not changed unexpectedly since your local knowledge of it was updated.

It is safer than:

```
git push --force
```

However, it does not eliminate every risk. Inspect remote changes and coordinate with collaborators first.

# **9.16. Undoing changes: reset, restore, revert, and checkout**

These commands are frequently confused.

Understanding their differences prevents data loss.

## **9.16.1.** `git restore`

Use `git restore` to restore working-tree files or staging-area entries from another source.

Discard unstaged changes in a file:

```
git restore src/payment.rs
```

Unstage a staged file:

```
git restore --staged src/payment.rs
```

Restore from a particular commit:

```
git restore --source=HEAD~1 src/payment.rs
```

Restore the file in both the index and working tree:

```
git restore --source=HEAD --staged --worktree src/payment.rs
```

These commands can discard work. Inspect the target file and Git status first.

## **9.16.2.** `git reset`

`git reset` changes the current branch position and/or staging area.

The three common modes are:

**Soft reset**

```
git reset --soft HEAD~1
```

Moves the current branch back one commit while keeping the changes staged.

**Mixed reset**

```
git reset --mixed HEAD~1
```

Moves the branch and resets the index, but keeps the working-tree changes.

**Hard reset**

```
git reset --hard HEAD~1
```

Moves the branch and resets both index and working tree.

Destructive operation

`--hard` can permanently discard tracked working-tree changes, and can overwrite untracked files or directories that obstruct writing the target tree. Use it only when you have verified what will be lost.

The Git reset documentation distinguishes these modes and also describes path-specific resets that affect the index without moving the current branch.

### **9.16.3. Reset comparison**

| Command         | Branch pointer | Index     | Working tree |
| --------------- | -------------- | --------- | ------------ |
| `reset --soft`  | Moves          | Unchanged | Unchanged    |
| `reset --mixed` | Moves          | Resets    | Unchanged    |
| `reset --hard`  | Moves          | Resets    | Resets       |

### **9.16.4.** `git revert`

Revert creates a new commit that reverses the changes introduced by an earlier commit.

```
git revert <commit-id>
```

Example:

```
git revert 5a4b3c2
```

This is usually the safer approach for undoing a change already shared on a collaboration branch.

The previous commit remains in history, and a new commit records the reversal.

Git officially describes revert as creating new commits that reverse the effects of earlier commits.


### **9.16.5. Reset versus revert**

| Requirement                                                  | Preferred operation          |
| ------------------------------------------------------------ | ---------------------------- |
| Unstage changes                                              | `git restore --staged`       |
| Discard local file modifications                             | `git restore`                |
| Undo a local unshared commit but keep changes staged         | `git reset --soft`           |
| Undo a local unshared commit but keep modifications unstaged | `git reset --mixed`          |
| Discard local changes and return to a known state            | `git reset --hard` with care |
| Reverse a published commit                                   | `git revert`                 |
| Restore a file from earlier history                          | `git restore --source`       |

### **9.16.6.**`git checkout`

`git checkout` is an older multifunction command that can switch branches and restore files.

Examples:

```
git checkout main
```

```
git checkout -- src/payment.rs
```

Modern Git provides more explicit commands:

- `git switch` for branch switching.
- `git restore` for restoring files.

These commands improve clarity and reduce accidental misuse.

# **9.17. Stashing temporary work**

Git stash temporarily saves changes so that you can return to a cleaner working tree.

Example:

```
git stash
```

Save with a descriptive message:

```
git stash push -m "WIP payment routing"
```

Include untracked files:

```
git stash push -u
```

Include ignored files as well:

```
git stash push -a
```

Use `-a` cautiously because it can include large generated and local files.

### **9.17.1. List stashes**

```
git stash list
```

### **9.17.2. Apply a stash**

```
git stash apply
```

Apply a specific stash:

```
git stash apply stash@{1}
```

### **9.17.3. Pop a stash**

```
git stash pop
```

This applies the stash and removes it from the stash list if successful.

### **9.17.4. Inspect a stash**

```
git stash show -p
```

### **9.17.5. Delete a stash**

```
git stash drop stash@{0}
```

Clear all stashes:

```
git stash clear
```

`stash clear` can remove useful work, so verify the list before using it.

### **9.17.6. Create a branch from a stash**

```
git stash branch feature/recovered-work stash@{0}
```

This creates a branch based on the original stash base and applies the stashed changes.

Use stash for short-term interruption management, not as a permanent backup mechanism.

# **9.18. Remote repositories**

Remote repositories allow developers to exchange commits and references.

A remote is a named reference to another repository location.

### **9.18.1. Add a remote**

```
git remote add origin https://github.com/example/payment-platform.git
```

`origin` is only a conventional name. A repository can have several remotes.

### **9.18.2. List remotes**

```
git remote -v
```

### **9.18.3. Inspect a remote**

```
git remote show origin
```

### **9.18.4. Change remote URL**

```
git remote set-url origin \
    https://github.com/example/payment-platform.git
```

### **9.18.5. Fetch changes**

```
git fetch origin
```

Fetch downloads objects and updates remote-tracking references without automatically merging them into the currently checked-out branch.

This is often the safest first step when inspecting remote changes.

### **9.18.6. Pull changes**

```
git pull
```

Conceptually, `git pull` performs a fetch followed by an integration operation, ordinarily merge or rebase depending on configuration and options.

Explicit merge-style pull:

```
git pull --no-rebase origin main
```

Explicit rebase-style pull:

```
git pull --rebase origin main
```

Fast-forward-only pull:

```
git pull --ff-only origin main
```

For professional workflows, understand what your team's pull policy does rather than relying on an unknown global default.

### **9.18.7. Push changes**

```
git push origin main
```

First push of a new branch:

```
git push -u origin feature/payment-api
```

The `-u` flag sets upstream tracking information.

Later pushes can generally use:

```
git push
```

### **9.18.8. Delete a remote branch**

```
git push origin --delete feature/payment-api
```

This removes the branch reference from the remote repository. It does not necessarily remove the underlying commit objects immediately.

### **9.18.9. Prune stale remote-tracking branches**

```
git fetch --prune origin
```

This removes local remote-tracking references for branches that no longer exist on the remote.

### **9.18.10. Git pull request workflow**

**Create feature branch**

**Commit and push changes**

**Open pull request**

**Review and CI validation**

**Merge into target branch**

Pull requests are hosting-platform collaboration objects. They are not a fundamental Git command.

# **9.19. Branching strategies and team workflows**

Git provides branching mechanisms but does not force one organizational workflow.

### **9.19.1. Centralized workflow**

Developers work on the main branch or a small number of shared branches.

This can be suitable for very small teams but requires careful coordination.

### **9.19.2. Feature branch workflow**

Each feature or bug fix is developed in its own branch.

Example:

```
main
  |
  +---- feature/merchant-onboarding
  |
  +---- feature/payment-routing
  |
  +---- fix/transaction-timeout
```

This is a common approach for software teams using pull requests.

### **9.19.3. GitHub Flow**

A simplified flow:

1. Maintain a deployable main branch.
2. Create a short-lived feature branch.
3. Commit and push changes.
4. Open a pull request.
5. Review and validate.
6. Merge.
7. Deploy according to the release process.

This works well with continuous integration and frequent delivery.

### **9.19.4. Git Flow**

Git Flow is a more structured branching model.

Typical branches:

| Branch      | Purpose                             |
| ----------- | ----------------------------------- |
| `main`      | Released production history         |
| `develop`   | Integration of upcoming development |
| `feature/*` | New features                        |
| `release/*` | Release preparation                 |
| `hotfix/*`  | Urgent production fixes             |

It can be useful where releases are planned and maintained in parallel.

However, it adds branch-management overhead and is not necessary for every team.

### **9.19.5. Trunk-based development**

Trunk-based development emphasizes integrating small changes into a shared mainline frequently.

Characteristics:

- Short-lived feature branches or direct commits under strict controls.
- Small changes.
- Frequent integration.
- Strong automated testing.
- Feature flags for incomplete functionality.
- Fast feedback.
- Minimal long-running divergence.

This model is often effective for teams practicing continuous integration.

### **9.19.6. Choosing a strategy**

| Situation                              | Possible approach                                     |
| -------------------------------------- | ----------------------------------------------------- |
| Small team and continuous delivery     | GitHub Flow or trunk-based                            |
| Large team with frequent integration   | Trunk-based with strong CI                            |
| Scheduled release trains               | Release branches or Git Flow-style practices          |
| Multiple supported production versions | Dedicated maintenance branches                        |
| Safety-critical controlled delivery    | Feature branches plus strict review and release gates |

For a fintech product, the correct workflow depends on release governance, audit requirements, deployment separation, and incident response—not just developer convenience.

### **9.19.7. Suggested workflow for a payment platform**

A practical model:

```
main
  |
  +---- feature/payment-authorization
  |
  +---- feature/merchant-management
  |
  +---- feature/terminal-management
  |
  +---- fix/payment-timeout
  |
  +---- release/2.1.0
```

Suggested policy:

- Protect `main`.
- Require pull requests.
- Require CI checks.
- Require peer review.
- Keep production release tags immutable.
- Require security review for high-risk changes.
- Use short-lived branches where practical.
- Track database migrations and API contract changes.
- Restrict who can approve deployment to production.

# **9.20. Tags and releases**

Tags identify specific points in repository history.

They are especially important for releases and deployments.

### **9.20.1. Lightweight tag**

```
git tag v1.0.0
```

A lightweight tag is a named reference to a commit.

### **9.20.2. Annotated tag**

```
git tag -a v1.0.0 -m "Release version 1.0.0"
```

An annotated tag records tag metadata and an explanatory message.

For official releases, annotated tags are generally preferable.

### **9.20.3. Tag a specific commit**

```
git tag -a v1.0.0 <commit-id> -m "Release 1.0.0"
```

### **9.20.4. List tags**

```
git tag
```

Filter:

```
git tag -l "v1.*"
```

### **9.20.5. Inspect a tag**

```
git show v1.0.0
```

### **9.20.6. Push tags**

```
git push origin v1.0.0
```

Push all tags:

```
git push origin --tags
```

Avoid pushing unintended development or temporary tags to production repositories.

### **9.20.7. Delete a tag**

Local:

```
git tag -d v1.0.0
```

Remote:

```
git push origin --delete v1.0.0
```

### **9.20.8. Semantic Versioning**

Semantic Versioning commonly uses:

```
MAJOR.MINOR.PATCH
```

For example:

```
2.4.1
```

| Component | Typical meaning                   |
| --------- | --------------------------------- |
| MAJOR     | Incompatible public API change    |
| MINOR     | Backward-compatible functionality |
| PATCH     | Backward-compatible bug fixes     |

Pre-release examples:

```
2.5.0-alpha.1
2.5.0-beta.2
2.5.0-rc.1
```

Versioning requirements should reflect the actual compatibility promises made by the project.

### **9.20.9. Release notes**

Generate a history summary:

```
git log --oneline v1.0.0..HEAD
```

Generate a change summary:

```
git diff --stat v1.0.0..v1.1.0
```

Use release notes to explain:

- Features.
- Fixes.
- Breaking changes.
- Security changes.
- Upgrade instructions.
- Database migrations.
- Compatibility requirements.

# **9.21. Advanced Git inspection and debugging**

Git provides several powerful tools for investigating history and identifying defects.

### **9.21.1.**`git log`

Useful forms:

```
git log --oneline --graph --decorate --all
```

```
git log --author="Developer"
```

```
git log --since="2026-01-01"
```

```
git log -- src/payment.rs
```

```
git log -p -- src/payment.rs
```

### **9.21.2.**`git blame`

Shows which commit last modified each line of a file.

```
git blame src/payment.rs
```

Useful for understanding the history of a specific line.

Do not interpret blame output as proof that a person is responsible for a bug. It identifies the author associated with the last change to a line, not the full context of its design or implementation.

### **9.21.3.**`git grep`

Search tracked repository content:

```
git grep "calculate_fee"
```

Search a particular branch or commit:

```
git grep "calculate_fee" main
```

It is useful for code investigation without needing a separate search utility.

### **9.21.4.**`git bisect`

Git bisect uses binary search to identify the commit that introduced a problem.

Start:

```
git bisect start
```

Mark the current version as bad:

```
git bisect bad
```

Mark a known good version:

```
git bisect good v1.0.0
```

Git checks out an intermediate commit.

Test the application and classify it:

```
git bisect good
```

or:

```
git bisect bad
```

Continue until Git identifies the first bad commit in the search range.

End:

```
git bisect reset
```

This is particularly useful when a regression could have been introduced somewhere in a long sequence of changes.

### **9.21.5. Automated bisect**

If a test script can identify whether a revision is good or bad:

```
git bisect start
git bisect bad
git bisect good v1.0.0

git bisect run ./scripts/test-regression.sh

git bisect reset
```

The test script should return an exit status corresponding to the documented bisect classification rules.

### **9.21.6.**`git range-diff`

Compare two versions of a patch series, especially after rebasing:

```
git range-diff main...feature-old main...feature-new
```

This helps reviewers understand how commits changed between two iterations.

### **9.21.7.**`git describe`

Create a human-readable name for the current commit based on reachable tags:

```
git describe --tags
```

A more descriptive result can indicate the most recent tag and the number of commits since it.

### **9.21.8.**`git reflog`

The reflog records changes to local references and HEAD.

```
git reflog
```

It can help recover commits after:

- Reset.
- Rebase.
- Branch switching.
- Accidental branch deletion.
- Other operations that move references.

Example output might show:

```
abc123 HEAD@{0}: reset: moving to HEAD~2
def456 HEAD@{1}: commit: add payment validation
```

If the commit is no longer reachable from a branch but remains available in the reflog:

```
git branch recovery/payment-work def456
```

Reflogs are local recovery records, not a substitute for backups. They expire according to repository configuration and maintenance policies.

### **9.21.9.**`git fsck --lost-found`

Investigate unreachable objects:

```
git fsck --lost-found
```

This may reveal objects that are no longer referenced by normal branches or tags.

Use `git show` or `git cat-file` to inspect recovered objects before attaching them to a branch.

# **9.22. Cherry-picking and patch workflows**

Cherry-picking applies the change introduced by a particular commit onto the current branch.

### **9.22.1. Basic cherry-pick**

```
git cherry-pick <commit-id>
```

Example:

A bug fix exists in a maintenance branch but is also required on the latest release branch.

```
main:            A --- B --- C
release/1.0:     A --- D
```

Cherry-pick D onto main:

```
git switch main
git cherry-pick <D>
```

Git creates a new commit applying the corresponding change to the current branch.

### **9.22.2. Cherry-pick a range**

```
git cherry-pick A..B
```

This selects commits reachable from `B` but not `A`, subject to the range semantics.

Inspect the selected history carefully before applying it.

### **9.22.3. Cherry-pick without committing**

```
git cherry-pick --no-commit <commit-id>
```

This applies the changes to the index and working tree without immediately creating the new commit.

### **9.22.4. Resolve cherry-pick conflicts**

```
git status
```

Resolve files and stage them.

Continue:

```
git cherry-pick --continue
```

Abort:

```
git cherry-pick --abort
```

### **9.22.5. Patch creation**

Create a patch for a commit:

```
git format-patch -1 <commit-id>
```

Apply it using:

```
git am <patch-file>
```

This is useful for email-based and patch-oriented contribution workflows.

# **9.23. Git worktrees**

A Git worktree allows multiple working directories to share one repository's object database.

This is useful when you need to work on two branches simultaneously.

### **9.23.1. Why use worktrees?**

Imagine you are developing a new feature and suddenly need to fix a production issue.

Without worktrees, you may need to stash or commit your unfinished feature work before switching branches.

With worktrees, you can create a separate directory for the emergency fix.

### **9.23.2. Create another worktree**

```
git worktree add -b hotfix/payment-timeout ../payment-hotfix main
```

This creates a new worktree and a new branch based on `main`.

Conceptually:

```
workspace/
├── payment-platform/
│   └── feature development
│
└── payment-hotfix/
    └── emergency fix
```

Both worktrees share the same Git object storage.

### **9.23.3. List worktrees**

```
git worktree list
```

### **9.23.4. Remove a worktree**

```
git worktree remove ../payment-hotfix
```

### **9.23.5. Prune stale worktree metadata**

```
git worktree prune
```

Worktrees are useful for:

- Parallel development.
- Release maintenance.
- Running tests on separate branches.
- Emergency fixes.
- Code review.
- Comparing different project states.

Git's worktree documentation explains how multiple working trees share repository data while maintaining separate working directories and checkout state.

# **9.24. Submodules and Git LFS**

Large repositories and dependencies require additional Git strategies.

## **9.24.1. Git submodules**

A submodule is a Git repository embedded inside another Git repository.

Example structure:

```
payment-platform/
├── src/
├── libs/
│   └── cryptographic-library/
└── .gitmodules
```

Add a submodule:

```
git submodule add \
    https://github.com/example/cryptographic-library.git \
    libs/cryptographic-library
```

The parent repository tracks the submodule's specific commit rather than copying all its files into its own object database.

### **Initialize submodules after cloning**

```
git submodule update --init --recursive
```

Clone including submodules:

```
git clone --recurse-submodules \
    https://github.com/example/payment-platform.git
```

Update to the recorded submodule commit:

```
git submodule update --recursive
```

### **Submodule considerations**

- Developers must initialize the submodule.
- The parent tracks a particular submodule commit.
- Updating the submodule normally requires committing the updated pointer in the parent.
- CI must retrieve the required submodule.
- Access credentials may need to work for multiple repositories.

Submodules are useful when independently maintained libraries need explicit version pinning.

## **9.24.2. Git Large File Storage (LFS)**

Git is optimized for source history and text-like content. Large binary files can create repository growth problems.

Git LFS stores large file contents separately and places lightweight pointer files in the Git repository.

Install Git LFS according to its official instructions:

```
git lfs install
```

Track files:

```
git lfs track "*.psd"
git lfs track "*.blend"
git lfs track "*.pdf"
```

Commit the LFS tracking configuration:

```
git add .gitattributes
git commit -m "chore: configure Git LFS"
```

Then add large files:

```
git add design-assets/
git commit -m "assets: add design source files"
```

Inspect:

```
git lfs ls-files
```

Pull LFS objects:

```
git lfs pull
```

### **Git LFS versus ordinary Git**

| Requirement      | Git                  | Git LFS                                   |
| ---------------- | -------------------- | ----------------------------------------- |
| Source code      | Excellent            | Generally unnecessary                     |
| Large images     | Can become expensive | Useful                                    |
| Blender files    | Can become expensive | Useful                                    |
| Large binaries   | Often unsuitable     | Useful                                    |
| Text diff review | Excellent            | Limited for binaries                      |
| Version history  | Native               | Pointer history plus separate LFS content |

LFS depends on server-side storage and hosting support. Include LFS retrieval in CI and backup planning.

# **9.25. Git hooks and automation**

Git hooks are scripts or programs executed at particular points in Git operations.

They are useful for automating checks and enforcing local repository policies.

### **9.25.1. Hook locations**

By default, hooks are stored under:

```
.git/hooks/
```

An alternative hook directory can be configured using:

```
git config core.hooksPath /path/to/hooks
```

Git's hook documentation describes the supported hook events and execution behavior.


### **9.25.2. Common hooks**

| Hook                 | When it runs                      | Typical use                          |
| -------------------- | --------------------------------- | ------------------------------------ |
| `pre-commit`         | Before commit creation            | Linting and tests                    |
| `prepare-commit-msg` | Before editing commit message     | Insert message template information  |
| `commit-msg`         | After message preparation         | Validate commit message              |
| `post-commit`        | After commit                      | Notifications                        |
| `pre-push`           | Before push                       | Tests and policy checks              |
| `pre-rebase`         | Before rebase                     | Prevent prohibited rebases           |
| `pre-receive`        | Before server accepts pushed refs | Server-side policy                   |
| `update`             | Per reference update              | Branch-level checks                  |
| `post-receive`       | After successful push reception   | Deployment triggers or notifications |

### **9.25.3. Example pre-commit hook**

A basic shell hook:

```
#!/bin/sh

set -eu

echo "Running formatting checks..."

cargo fmt --all -- --check

echo "Running tests..."

cargo test --workspace

echo "Pre-commit checks passed."
```

Save it as:

```
.git/hooks/pre-commit
```

On Linux/macOS:

```
chmod +x .git/hooks/pre-commit
```

This example assumes a Rust project.

For mixed-language repositories, use a project script that determines the appropriate validation steps.

### **9.25.4. Commit message validation**

A `commit-msg` hook can reject messages that do not follow project conventions.

For example, require a recognized prefix:

```
feat:
fix:
docs:
refactor:
test:
build:
ci:
chore:
```

The hook receives the path of the proposed commit message as an argument.

### **9.25.5. Client-side hooks are not a security boundary**

Local hooks can be bypassed or absent in another developer's clone.

For example:

```
git commit --no-verify
```

Therefore, important controls must also exist on the server or in CI:

- Required tests.
- Review approvals.
- Security scans.
- Branch protections.
- Deployment policies.
- Commit-signature requirements where appropriate.

### **9.25.6. Hook managers**

Tools such as Husky and pre-commit simplify managing shared project hooks.

- [Husky](https://typicode.github.io/husky/?utm_source=chatgpt.com)
- [pre-commit framework](https://pre-commit.com/?utm_source=chatgpt.com)

For a team, version the hook configuration and ensure that developers can install the same checks consistently.

# **9.26. Git security and supply-chain practices**

Git records project history, but the repository itself can become a supply-chain risk if access, secrets, dependencies, or release provenance are not managed properly.

### **9.26.1. Authentication methods**

Common remote authentication approaches include:

- SSH keys.
- HTTPS authentication using a supported credential mechanism.
- Personal access tokens.
- Managed identity or platform-specific authentication.
- Credential helpers.

Avoid embedding credentials directly in remote URLs:

```
https://username:token@example.com/repo.git
```

Such credentials can be exposed through configuration, terminal history, logs, or copied files.

### **9.26.2. SSH authentication**

Generate an SSH key:

```
ssh-keygen -t ed25519 -C "developer@example.com"
```

Start or use an SSH agent, then add the key:

```
ssh-add ~/.ssh/id_ed25519
```

The public key can be registered with a compatible Git hosting service.

Check connectivity:

```
ssh -T git@github.com
```

Do not share the private key.

Use an appropriate passphrase and key-management process.

### **9.26.3. HTTPS credential management**

Use a supported credential helper.

Inspect configuration:

```
git config --show-origin --get-all credential.helper
```

Do not assume credentials are encrypted merely because Git uses HTTPS. Protect local credential stores and use short-lived or appropriately scoped credentials where possible.

### **9.26.4. Signed commits**

Commit signing allows a cryptographic signature to be embedded in the commit object.

This can provide evidence that a commit was signed using a particular key.

Git supports signing formats including OpenPGP, SSH, and X.509 depending on the configured environment.

Example using SSH signing:

```
git config --global gpg.format ssh

git config --global user.signingkey \
    ~/.ssh/id_ed25519.pub

git config --global commit.gpgsign true
```

Create a signed commit:

```
git commit -S -m "feat: add terminal monitoring"
```

Verify:

```
git log --show-signature -1
```

The verification environment must trust the appropriate public key.

**Important:** A valid signature verifies a relationship to a key. It does not prove that the code is correct, safe, reviewed, or compliant.

### **9.26.5. Signed tags**

Create a signed annotated tag:

```
git tag -s v2.0.0 -m "Release 2.0.0"
```

Verify it:

```
git tag -v v2.0.0
```

Signed tags can provide a verifiable release marker.

### **9.26.6. Secret scanning**

Scan repository history for potentially exposed secrets.

Tools include:

- Gitleaks.
- TruffleHog.
- Git hosting platform secret scanning.
- Organization-wide code security tools.

Example with Gitleaks:

```
gitleaks git .
```

The exact invocation may vary by installed version.

A secret-scanning workflow should include:

- Developer workstation checks.
- Pull-request scanning.
- Default-branch scanning.
- Historical repository scanning.
- Alert handling.
- Credential revocation and rotation.
- Documented incident response.

Where supported, hosting platforms can block merges when secret-scanning findings meet configured rules. GitHub documents such a control as an available ruleset capability, with availability and preview status dependent on the product plan.

### **9.26.7. Branch protection**

Protected branch rules and rulesets can enforce controls such as:

- Pull request reviews.
- Required CI status checks.
- Signed commits.
- Linear history.
- Conversation resolution.
- Deployment checks.
- Restrictions on force pushes.
- Restrictions on branch deletion.
- Merge queues.

These controls are particularly useful for production branches.

### **9.26.8. Repository security checklist**

- Use SSH or secure HTTPS authentication.
- Protect private keys.
- Avoid credentials in remote URLs.
- Use least-privilege repository access.
- Enable branch protection.
- Require code review for important branches.
- Run secret scanning.
- Review dependency changes.
- Verify release tags.
- Protect production branches.
- Restrict force pushes.
- Protect CI secrets.
- Audit repository membership and access.
- Scan historical commits when necessary.

# **9.27. Git in a professional fintech SDLC**

For payment-processing software, Git should be treated as an important part of the software supply chain and audit trail.

It is not merely a tool for saving code.

### **9.27.1. Repository structure**

A payment platform could be organized as a monorepo:

```
payment-platform/
├── services/
│   ├── payment-switch/
│   ├── merchant-service/
│   ├── terminal-management/
│   ├── notification-service/
│   └── reporting-service/
│
├── libraries/
│   ├── payment-contracts/
│   ├── cryptography/
│   └── common/
│
├── infrastructure/
│   ├── docker/
│   ├── kubernetes/
│   ├── terraform/
│   └── monitoring/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── security/
│   └── operations/
│
├── scripts/
├── .github/
│   └── workflows/
│
├── .gitignore
└── README.md
```

Alternatively, use separate repositories where service ownership, permissions, release cycles, or security boundaries justify it.

### **9.27.2. Repository separation**

| Repository                 | Content                                     |
| -------------------------- | ------------------------------------------- |
| Core payment switch        | Transaction routing and processing          |
| Terminal management        | Terminal lifecycle and configuration        |
| Merchant platform          | Merchant onboarding and administration      |
| Shared contracts           | API schemas and event models                |
| Infrastructure             | Deployment and infrastructure configuration |
| Documentation              | Technical standards and governance          |
| Embedded terminal software | Device-specific firmware and source         |

Choose a monorepo or multi-repo architecture based on coupling, deployment boundaries, ownership, access-control needs, and build complexity.

### **9.27.3. Pull request requirements**

A production-bound pull request should normally include:

- Problem statement.
- Scope of the change.
- Implementation summary.
- Test evidence.
- Database migration impact.
- API compatibility impact.
- Security impact.
- Operational impact.
- Rollback considerations.
- Related issue or requirement reference.

### **9.27.4. Risk-based review**

For a payment switch or security-sensitive platform, changes should receive review proportional to their risk.

| Change                   | Suggested review focus                     |
| ------------------------ | ------------------------------------------ |
| Documentation            | Accuracy and traceability                  |
| UI styling               | Usability and accessibility                |
| Merchant management      | Authorization and business rules           |
| Payment routing          | Transaction integrity and correctness      |
| Cryptographic processing | Security design and independent review     |
| PIN/key management       | Applicable PCI and key-management controls |
| Infrastructure changes   | Network, identity, logging, and resilience |
| Production configuration | Change authorization and rollback          |

### **9.27.5. Traceability**

A well-managed repository can connect:

```
Business Requirement
      |
      v
Work Item / Issue
      |
      v
Feature Branch
      |
      v
Pull Request
      |
      v
Reviewed Commits
      |
      v
CI Test Results
      |
      v
Release Tag
      |
      v
Deployment Record
```

This supports engineering governance and audit preparation.

However, Git history alone is not a complete audit system. Protect repository permissions, retain relevant CI and deployment evidence, and maintain formal change-management records where required.

### **9.27.6. Database migrations**

Database migrations should be version-controlled.

Example:

```
migrations/
├── 001_create_merchants.sql
├── 002_create_transactions.sql
├── 003_add_idempotency_key.sql
└── 004_add_terminal_status.sql
```

Use a migration framework or controlled migration process rather than relying on manual production SQL changes.

Review:

- Migration ordering.
- Backward compatibility.
- Locking behavior.
- Data transformation.
- Rollback strategy.
- Deployment sequencing.
- Application compatibility during rolling deployment.

### **9.27.7. Configuration management**

Version-control non-secret configuration:

```
config/
├── development.example.toml
├── staging.example.toml
└── production.example.toml
```

Do not commit production credentials or private keys.

Where appropriate, store templates and document which values must be supplied through a secret-management system.

### **9.27.8. Security and compliance traceability**

For a fintech SDLC, Git controls can support evidence for:

- Change authorization.
- Peer review.
- Segregation of duties.
- Version-controlled configuration.
- Source code history.
- Security remediation.
- Release identification.
- Controlled deployment.

But Git itself does not prove compliance with PCI DSS, ISO 27001, SOC 2, or applicable regulatory controls. The full process includes governance, testing, access management, monitoring, deployment control, and evidence retention.

# **9.28. Continuous integration with Git**

Git becomes much more valuable when integrated with automated validation.

A CI system can execute checks every time a pull request is opened or a branch is updated.

### **9.28.1. Typical CI pipeline**

**Push / Pull request**

**Checkout source code**

**Lint and format**

**Type checking**

**Unit tests**

**Security scans**

**Build and integration checks**

**Review and merge eligibility**

### **9.28.2. Example GitHub Actions workflow**

A simplified TypeScript project:

```
name: TypeScript CI

on:
  pull_request:
    branches:
      - main

  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Type check
        run: npm run typecheck

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

This is an illustrative workflow. For production, pin third-party actions to reviewed full commit SHAs, choose a supported Node.js version, and maintain the workflow according to organizational security policy.

### **9.28.3. Branch protection with CI**

A protected main branch can require:

- Successful CI.
- Specific review approvals.
- Conversation resolution.
- Signed commits where required.
- Successful deployment checks.
- No force pushes.
- No unauthorized branch deletion.

A merge queue can also validate pull requests against the latest target branch and queued changes in busy repositories.

# **9.29. Advanced Git configuration and productivity**

### **9.29.1. Useful aliases**

Configure shortcuts:

```
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
```

A useful graph alias:

```
git config --global alias.lg \
"log --oneline --graph --decorate --all"
```

Use it:

```
git lg
```

You can create more advanced aliases using Git's configuration syntax, but avoid aliases that hide destructive operations.

### **9.29.2. Useful configuration**

```
git config --global core.autocrlf input
```

Line-ending behavior should be chosen according to the operating systems and project conventions.

```
git config --global diff.colorMoved zebra
```

Highlights moved lines in diffs.

```
git config --global merge.conflictStyle zdiff3
```

Provides enhanced conflict context, including common-base information in supported Git versions.

For shared repositories, explicitly configure line-ending behavior using `.gitattributes` rather than relying solely on each developer's personal configuration.

### **9.29.3.**`.gitattributes`

`.gitattributes` controls how Git handles particular file types and paths.

Example:

```
# Normalize text files to LF in the repository
* text=auto

# Explicit text files
*.rs text eol=lf
*.py text eol=lf
*.ts text eol=lf
*.js text eol=lf
*.json text eol=lf
*.md text eol=lf

# Windows scripts
*.bat text eol=crlf

# Binary files
*.png binary
*.jpg binary
*.pdf binary
*.woff2 binary
```

Useful for:

- Line endings.
- Binary-file handling.
- Diff behavior.
- Merge behavior.
- Language-specific attributes.
- Repository portability.

### **9.29.4. Rename detection**

Git can detect file renames when comparing snapshots.

It does not fundamentally store a dedicated rename object for every rename operation. Rename detection is derived during diff and merge processing.

This explains why Git can often recognize a file that was renamed and modified even without a special rename record.

### **9.29.5. Sparse checkout**

Sparse checkout allows only selected portions of a repository's working tree to be populated.

Example:

```
git sparse-checkout init --cone
```

Select directories:

```
git sparse-checkout set services/payment-switch docs
```

This can reduce the working-tree footprint of a large monorepo.

It does not necessarily mean Git has retrieved only those paths' history; sparse checkout controls the working-tree materialization. Pair it with partial clone techniques when reducing object downloads is also necessary.

### **9.29.6. Partial clone**

A partial clone can avoid downloading certain objects immediately.

For example:

```
git clone --filter=blob:none \
    https://github.com/example/large-repository.git
```

This delays fetching file-content blobs until they are needed.

It is useful for very large repositories, but relies on compatible server support and changes the behavior of object retrieval.

### **9.29.7. Shallow clone**

A shallow clone limits how much commit history is fetched.

```
git clone --depth 1 \
    https://github.com/example/payment-platform.git
```

This is useful for some CI jobs when full history is unnecessary.

It can interfere with operations that require older ancestry, full changelog generation, version description, or complete bisect history.

Use full history for jobs that need reliable release metadata or historical analysis.

# **9.30. Important Git command reference**

## **Repository and status**

| Command              | Purpose                 |
| -------------------- | ----------------------- |
| `git init`           | Initialize repository   |
| `git clone URL`      | Clone repository        |
| `git status`         | Show working-tree state |
| `git rev-parse HEAD` | Resolve current commit  |
| `git remote -v`      | List remote URLs        |
| `git config --list`  | View configuration      |

## **File and commit operations**

| Command                     | Purpose                              |
| --------------------------- | ------------------------------------ |
| `git add FILE`              | Stage file                           |
| `git add -A`                | Stage all changes                    |
| `git add -p`                | Stage selected changes interactively |
| `git diff`                  | Show unstaged changes                |
| `git diff --staged`         | Show staged changes                  |
| `git commit`                | Create commit                        |
| `git commit --amend`        | Replace the latest commit            |
| `git restore FILE`          | Restore working-tree file            |
| `git restore --staged FILE` | Unstage file                         |
| `git rm FILE`               | Remove tracked file                  |
| `git mv OLD NEW`            | Move or rename a file                |

## **Branches and merging**

| Command                  | Purpose                     |
| ------------------------ | --------------------------- |
| `git branch`             | List branches               |
| `git branch -a`          | List all visible branches   |
| `git switch BRANCH`      | Switch branch               |
| `git switch -c BRANCH`   | Create and switch           |
| `git branch -d BRANCH`   | Delete merged branch        |
| `git merge BRANCH`       | Merge branch                |
| `git merge --abort`      | Abort merge                 |
| `git rebase BRANCH`      | Rebase current branch       |
| `git rebase -i HEAD~N`   | Interactive rebase          |
| `git cherry-pick COMMIT` | Apply a commit              |
| `git worktree add`       | Create another working tree |

## **Undo and recovery**

| Command                    | Purpose                                            |
| -------------------------- | -------------------------------------------------- |
| `git reset --soft HEAD~1`  | Undo latest commit but keep staged changes         |
| `git reset --mixed HEAD~1` | Undo latest commit and unstage changes             |
| `git reset --hard HEAD~1`  | Reset branch and discard tracked changes           |
| `git revert COMMIT`        | Create commit reversing changes                    |
| `git stash push`           | Temporarily save changes                           |
| `git stash pop`            | Restore and remove stash                           |
| `git reflog`               | Inspect recent reference movements                 |
| `git fsck`                 | Verify repository object connectivity and validity |

## **Remote operations**

| Command                       | Purpose                                   |
| ----------------------------- | ----------------------------------------- |
| `git fetch`                   | Download remote updates                   |
| `git pull`                    | Fetch and integrate                       |
| `git push`                    | Upload commits and refs                   |
| `git push -u`                 | Push and set upstream                     |
| `git push --force-with-lease` | Carefully update rewritten remote history |
| `git fetch --prune`           | Remove stale remote-tracking refs         |
| `git remote add`              | Add remote                                |
| `git remote set-url`          | Change remote URL                         |

## **Inspection and history**

| Command                | Purpose                                   |
| ---------------------- | ----------------------------------------- |
| `git log`              | Commit history                            |
| `git show COMMIT`      | Show commit details                       |
| `git blame FILE`       | Inspect line history                      |
| `git grep TEXT`        | Search tracked files                      |
| `git bisect`           | Binary-search history                     |
| `git describe --tags`  | Describe current commit relative to a tag |
| `git range-diff`       | Compare patch series                      |
| `git cat-file`         | Inspect Git objects                       |
| `git ls-tree`          | Inspect directory tree objects            |
| `git count-objects -v` | Inspect object storage                    |

The official Git reference provides a complete index of porcelain and plumbing commands.

# **9.31. Common Git mistakes and how to avoid them**

| Mistake                                | Consequence                          | Better approach                                         |
| -------------------------------------- | ------------------------------------ | ------------------------------------------------------- |
| Committing everything blindly          | Unrelated changes end up together    | Review `git diff --staged`                              |
| Using `reset --hard` casually          | Work can be discarded                | Save or inspect changes first                           |
| Force-pushing shared history           | Collaborators' work can be disrupted | Coordinate and use `--force-with-lease` where justified |
| Committing secrets                     | Credentials may persist in history   | Scan and use secret management                          |
| Using huge binaries without LFS        | Repository growth                    | Evaluate LFS                                            |
| Long-lived branches                    | Merge complexity and drift           | Integrate small changes frequently                      |
| Unclear commit messages                | Difficult history review             | Use meaningful messages                                 |
| Treating a branch as a backup          | Branch may be deleted or reset       | Use remote backup and release tags                      |
| Pulling without understanding strategy | Unexpected merge or rebase           | Configure explicit team policy                          |
| Mixing formatting and logic changes    | Difficult reviews                    | Separate commits                                        |
| Ignoring CI failures                   | Broken main branch                   | Resolve validation failures before merge                |
| Deleting branches before verifying     | Loss of accessible references        | Inspect merged history and backups                      |

### **9.31.1. Recover from accidental reset**

Start with:

```
git reflog
```

Find the desired earlier commit:

```
def456 HEAD@{1}: commit: add transaction validation
```

Create a recovery branch:

```
git branch recovery/transaction-work def456
```

Inspect it:

```
git switch recovery/transaction-work
```

This is usually safer than trying multiple reset commands blindly.

### **9.31.2. Recover a deleted local branch**

Inspect reflog:

```
git reflog --all
```

Identify its previous tip and recreate the branch:

```
git branch feature/recovered <commit-id>
```

This only works while the relevant commit remains available in the repository.

### **9.31.3. Accidentally committed a secret**

Do not simply delete the secret in a later commit.

Take these steps:

1. Revoke or rotate the exposed credential immediately.
2. Determine what systems and environments it could access.
3. Review repository access and logs.
4. Remove the secret from current source files.
5. Follow a controlled history rewrite if necessary.
6. Coordinate with all repository users.
7. Rescan the history and all relevant branches, tags, and releases.

History rewriting does not undo the exposure. Credential rotation is the urgent control.

# **9.32. Practical Git project — Payment platform repository**

Build a sample repository to exercise the concepts.

### **9.32.1. Initialize**

```
mkdir payment-platform
cd payment-platform

git init

git branch -M main
```

### **9.32.2. Create project structure**

```
payment-platform/
├── src/
│   ├── main.py
│   └── payment.py
│
├── tests/
│   └── test_payment.py
│
├── docs/
│   └── architecture.md
│
├── .gitignore
├── .gitattributes
└── README.md
```

### **9.32.3. Initial commit**

```
git add .
git status
git diff --staged
git commit -m "chore: initialize payment platform"
```

### **9.32.4. Create feature branch**

```
git switch -c feature/payment-validation
```

Modify `src/payment.py` and add tests.

Commit:

```
git add src/payment.py tests/test_payment.py

git commit -m "feat: validate payment amounts"
```

### **9.32.5. Add a bug fix branch**

```
git switch main

git switch -c fix/transaction-identifier
```

Modify the relevant code, add tests, and commit.

### **9.32.6. Integrate features**

Bring the latest mainline into your feature branch:

```
git switch feature/payment-validation

git merge main
```

Or use a rebase policy:

```
git rebase main
```

Choose one approach for the exercise and examine how the resulting history differs.

### **9.32.7. Create a release tag**

```
git switch main

git tag -a v1.0.0 -m "Initial payment platform release"
```

### **9.32.8. Connect a remote repository**

```
git remote add origin \
    https://github.com/example/payment-platform.git
```

Push:

```
git push -u origin main
git push origin --tags
```

### **9.32.9. Add CI**

Create a GitHub Actions workflow that runs:

- Formatting checks.
- Static analysis.
- Unit tests.
- Dependency checks.
- Build validation.

Require the workflow to pass before merging to `main`.

### **9.32.10. Exercise recovery**

Create several commits and deliberately test:

- Unstaging.
- Restoring files.
- Soft reset.
- Mixed reset.
- Revert.
- Stashing.
- Reflog recovery.
- Merge conflict resolution.
- Rebase conflict resolution.

Do this in a disposable practice repository rather than a production codebase.

# **9.33. Professional Git workflow checklist**

## **Before development**

- Confirm the repository and branch.
- Pull or fetch recent changes.
- Review outstanding local modifications.
- Create a focused feature or fix branch.
- Understand relevant project conventions.
- Check applicable work items and acceptance criteria.

## **During development**

- Make small, coherent changes.
- Test frequently.
- Commit meaningful units of work.
- Keep generated artifacts out of source history unless required.
- Do not commit secrets.
- Keep the branch reasonably current.
- Review staged changes before each commit.

## **Before pull request**

- Inspect the full diff.
- Run relevant tests.
- Check formatting and static analysis.
- Verify migration compatibility.
- Verify API and event contracts.
- Review logs for sensitive data.
- Update documentation where needed.
- Check the commit history.
- Prepare rollback considerations for risky changes.

## **Before merging**

- Confirm approvals.
- Check CI status.
- Resolve review comments.
- Confirm base branch.
- Check conflicts.
- Verify protection rules.
- Use the team's approved merge strategy.

## **Before release**

- Select the release commit.
- Verify tests and build artifacts.
- Review dependency changes.
- Create an annotated or signed tag as appropriate.
- Prepare release notes.
- Record deployment evidence.
- Confirm rollback procedure.
- Preserve required audit records.

# **9.34. Knowledge assessment**

You should be able to explain and demonstrate these concepts without relying on notes.

### **Version control foundations**

1. What is version control?
2. What is the difference between centralized and distributed version control?
3. What is Git?
4. What is the difference between Git and GitHub?
5. Why does Git allow local commits without internet connectivity?
6. What does it mean that Git is content-addressed?

### **Git architecture**

7. Explain the working tree, staging area, and repository.
8. What is the purpose of `.git/index`?
9. What are Git objects?
10. What is a blob?
11. What is a tree?
12. What is a commit object?
13. What is a tag object?
14. What is a packfile?
15. What is the difference between a commit and a branch?
16. What is the purpose of `HEAD`?
17. What are remote-tracking branches?
18. What is the difference between SHA-1 and SHA-256 repository formats?

### **Daily operations**

19. What does `git add` do?
20. How is `git diff` different from `git diff --staged`?
21. What does `git commit` record?
22. What is a useful commit message?
23. What is the difference between author and committer?
24. What does `.gitignore` do?
25. Why does `.gitignore` not remove an already tracked file?

### **Branching and integration**

26. Why are Git branches inexpensive?
27. What is a fast-forward merge?
28. What is a three-way merge?
29. What is a merge commit?
30. What is a squash merge?
31. What is a merge conflict?
32. How do you resolve a conflict?
33. What does `git rebase` do?
34. Why does rebase change commit identifiers?
35. Why should you avoid rewriting shared history?
36. What is the difference between `--force` and `--force-with-lease`?

### **Undo and recovery**

37. What is the difference between `reset`, `restore`, and `revert`?
38. What is the difference between soft, mixed, and hard reset?
39. What is the purpose of `git stash`?
40. What is the reflog?
41. How can you recover an accidentally deleted branch?
42. How can you identify the commit that introduced a bug?
43. What is `git bisect`?

### **Collaboration and advanced features**

44. What is the difference between fetch and pull?
45. What is an upstream branch?
46. What is the purpose of a tag?
47. What is Semantic Versioning?
48. What is a Git submodule?
49. What problem does Git LFS solve?
50. What is a Git worktree?
51. What are Git hooks?
52. Why should client-side hooks not be treated as the only enforcement mechanism?
53. What is commit signing?
54. What is the difference between a hash and a signature?

### **Professional engineering**

55. What is a protected branch?
56. What should a pull request contain?
57. What should be required before production merge?
58. How does Git support traceability in a regulated SDLC?
59. How should a team handle exposed credentials in repository history?
60. How would you design a Git workflow for a multi-service fintech organization?

# **9.35. Further reading and official references**

| Resource                                                                                                                                                                                                                       | Focus                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| [Pro Git book](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects?utm_source=chatgpt.com)                                                                                                                                | Complete Git learning resource |
| [Git command reference](https://git-scm.com/docs/git?utm_source=chatgpt.com)                                                                                                                                                   | Official command documentation |
| [Git internals: objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects?utm_source=chatgpt.com)                                                                                                                      | Blob, tree, commit, tag        |
| [Git internals: packfiles](https://git-scm.com/book/en/v2/Git-Internals-Packfiles?utm_source=chatgpt.com)                                                                                                                      | Object compression and storage |
| [Git branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell.html?utm_source=chatgpt.com)                                                                                                  | Branch architecture            |
| [Git rebase documentation](https://git-scm.com/docs/git-rebase?utm_source=chatgpt.com)                                                                                                                                         | Rebase behavior and recovery   |
| [Git reset documentation](https://git-scm.com/docs/git-reset?utm_source=chatgpt.com)                                                                                                                                           | Reset modes                    |
| [Git revert documentation](https://git-scm.com/docs/git-revert?utm_source=chatgpt.com)                                                                                                                                         | Reversing commits              |
| [Git revision syntax](https://git-scm.com/docs/gitrevisions?utm_source=chatgpt.com)                                                                                                                                            | Commit references and ranges   |
| [Git hooks documentation](https://git-scm.com/docs/githooks?utm_source=chatgpt.com)                                                                                                                                            | Hook events and behavior       |
| [Git worktree documentation](https://git-scm.com/docs/git-worktree?utm_source=chatgpt.com)                                                                                                                                     | Multiple working trees         |
| [Git hash-function transition](https://git-scm.com/docs/hash-function-transition?utm_source=chatgpt.com)                                                                                                                       | SHA-1 and SHA-256              |
| [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches?ref=the-thinking-lens.com\&utm_source=chatgpt.com) | Review and merge protections   |
| [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets?utm_source=chatgpt.com)                                            | Repository governance controls |
| [Git Large File Storage](https://git-lfs.com/?utm_source=chatgpt.com)                                                                                                                                                          | Large asset management         |
| [Conventional Commits](https://conventionalcommits.org/?utm_source=chatgpt.com)                                                                                                                                                | Commit message conventions     |

## **Completion checkpoint**

Git should now be understood as more than a command-line tool for uploading code. Its object database, references, index, and commit graph provide a powerful mechanism for recording and distributing project history.

The most important concepts to master are:

1. Understand the working tree, index, and repository.
2. Understand blobs, trees, commits, references, and packfiles.
3. Use branches to isolate changes.
4. Know when to merge and when to rebase.
5. Understand conflict resolution rather than blindly selecting one side.
6. Know the differences between `reset`, `restore`, and `revert`.
7. Use remotes, tags, and worktrees effectively.
8. Use hooks and CI to automate quality checks.
9. Protect repository history, credentials, and release artifacts.
10. Establish a reviewable and auditable workflow.

For a fintech organization, Git provides an important foundation for change traceability, controlled collaboration, and release management. Its value is greatest when it is integrated with code review, CI/CD, security scanning, access control, testing, and formal change governance.