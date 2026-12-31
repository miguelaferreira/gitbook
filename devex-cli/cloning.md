---
description: How devex clones git repositories, over SSH or HTTPS
---

# Cloning repositories

Both `devex gitlab clone` and `devex github clone` discover a set of repositories through the platform's API and then clone them one by one.
This page describes what is common to both commands: the transport protocols, how SSH authentication works, and which kinds of repositories are supported.

## What gets cloned

* Each repository is cloned under the local path given to the command, in a directory that mirrors its path on the platform (`group/sub-group/project` on GitLab, `organization/repository` on GitHub).
* Tags are not fetched.
* Repositories that are already cloned are left untouched: the tool reports them as already cloned and moves on. It does not pull new commits.
* With `--recurse-submodules` the submodules are initialized while cloning, and for repositories that were already cloned the tool tries to initialize and update their submodules anyway.
* A repository that fails to clone is reported as a warning and does not stop the run.

Because of this, the commands can be run again at any time to pick up repositories that were created since the last run.

## Cloning protocols

The protocol is chosen with `-c`, `--clone-protocol`. Valid values are `SSH` (the default) and `HTTPS`; the value is case-insensitive.

### HTTPS

To clone via `HTTPS` (option `--clone-protocol=https`) the host does not need any setup.
Public repositories are cloned anonymously.
For private repositories the token set on the environment (`GITLAB_TOKEN` or `GITHUB_TOKEN`) is used as the password.

### SSH

To clone via `SSH` (option `--clone-protocol=ssh`, the default) the host where the tool runs needs to be set up for SSH access to the git server, in the same way it would be for the `git` and `ssh` commands.
The tool never prompts, neither for passwords and passphrases nor to accept an unknown host.
There are two requirements, and they apply to both public and private repositories.

#### 1. The server must be a known host

The known hosts file (`${HOME}/.ssh/known_hosts`) must contain an entry for the git server.
Connecting to the server once with `ssh` and accepting its host key, after checking the fingerprint against the ones published by [GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) or [GitLab](https://docs.gitlab.com/ee/user/gitlab_com/#ssh-host-keys-fingerprints), populates the file.

```text
ssh -T git@github.com
ssh -T git@gitlab.com
```

Host keys of type `ssh-ed25519`, `ecdsa-sha2-nistp256` and `ssh-rsa` are all supported.
When the file holds several entries for the same host, the strongest one is preferred (Ed25519, then ECDSA, then RSA), so a stale entry of a weaker type left behind in the file does not get in the way.

#### 2. A key that the server accepts must be available

The key can come from any of the following places.

* **A private key in a default location**, for example `${HOME}/.ssh/id_ed25519` or `${HOME}/.ssh/id_rsa`. Because the tool does not ask for a passphrase, a key file that is protected by one only works when the key is loaded in an SSH agent.
* **The SSH client configuration** (`${HOME}/.ssh/config`), with an entry for the git server that points to the key with `IdentityFile`. The configuration file is used as it is.
* **An SSH agent.** The agent is found through the `SSH_AUTH_SOCK` environment variable, or through an `IdentityAgent` directive in the SSH client configuration. This covers `ssh-agent` as well as the agents offered by password managers such as 1Password, and it is the way to use passphrase-protected keys and keys that never leave the agent.

When the agent holds several keys, the SSH client configuration can pin the one to use for a host, in the same way as for OpenSSH: point `IdentityFile` at the public key and set `IdentitiesOnly yes`.

```text
Host github.com
  IdentityFile ~/.ssh/github.pub
  IdentitiesOnly yes
```

Keys of a type the tool cannot handle (for example hardware-backed `sk-` keys or certificates) are skipped. They are mentioned in the output only with `--debug` or `--trace`.

See [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) and [GitLab's documentation on configuring SSH access](https://docs.gitlab.com/ee/ssh/) for more information on how to set keys up.

## SHA-256 repositories

Git repositories use either the SHA-1 or the newer SHA-256 object format.
Since version 1.2.15 the tool clones both.

The built-in git implementation only supports SHA-1.
When a clone fails and the remote repository turns out to use SHA-256, the tool clones it with the `git` executable instead.
The same applies to initializing the submodules of a SHA-256 repository that is already cloned.
This happens automatically, per repository, but it has some consequences.

* The `git` executable must be installed and discoverable through the environment's `PATH` variable, in a version that supports SHA-256 (2.29 or later). Without it SHA-256 repositories fail to clone, while SHA-1 repositories are not affected.
* Over `SSH`, `git` connects with the system's `ssh` command and not with the tool's built-in SSH client, so the setup that works for `git clone` on the command line is what counts.
* Over `HTTPS`, the token is handed to `git` through its environment. It shows up neither in the process arguments nor in the configuration of the clone.

## Troubleshooting

By default the tool prints one line per repository.
When a clone fails, run the command again with `--verbose` to see why, or with `--debug` to also see what the SSH and HTTP clients are doing.
See [Common command line options](overview.md#common-command-line-options).
