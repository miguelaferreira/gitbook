# Overview

## Getting started

To install the `devex` command line tool you can either download [a version from GitHub](https://github.com/miguelaferreira/devex-cli/releases) or use Homebrew to install the latest version on either Linux or macOS.

```text
brew install miguelaferreira/tools/devex-cli
```

That formula installs a native binary, which has no dependencies and starts instantly.
Native binaries are built for Linux \(amd64 and arm64\) and for macOS on Apple silicon \(arm64\).

On other platforms, such as macOS on Intel, install the JVM version of the tool instead.
It offers the same commands, is built from source during installation, and needs Java 25 to run.

```text
brew install miguelaferreira/tools/devex-cli-jdk
```

Both formulas install a `devex` executable, so only one of them can be installed at a time.
To check which version is installed run `devex --version`.

The source code is available at [https://github.com/miguelaferreira/devex-cli](https://github.com/miguelaferreira/devex-cli).

## Introduction

The `devex` command line tool is actually a collection of tools that automate some of the gruntwork that developers need to do.
For example, and this is the first use-case the tool supports, GitLab offers a feature called Groups that helps to manage and organise multiple repositories.
When developing on a project that hosts its codebase in GitLab it can be useful to clone all the repositories in the same group while preserving the path hierarchy of the group.
The `devex` command line tool offers a sub-command that does just that, in this case `devex gitlab clone`.
The equivalent operation on GitHub would be to clone an entire organization, the command for that is `devex github clone`.
Both commands can also clone all the repositories of a user.

As you probably noticed already the tools offered are organised in sub-commands.
These tools help in automating tasks performed against APIs \(such as GitLab, GitHub or AWS\) as well as tools \(such as git or terraform\).
The tools, and the respective sub-commands, are typically named after the thing they automate against.

## Tools

| Command | What it does |
| :--- | :--- |
| [`devex gitlab clone`](gitlab.md#clone) | Clone a GitLab group with all its sub-groups and projects, or all the projects of a GitLab user. |
| [`devex github clone`](github.md#clone) | Clone all the repositories of a GitHub organization, or of a GitHub user. |
| [`devex terraform taint-secrets`](terraform.md#taint-secrets) | Taint \(or untaint\) all resources holding secrets in the state of a terraform module. |

What the two clone commands have in common, such as the SSH setup and the support for SHA-256 repositories, is described in [Cloning repositories](cloning.md).

## Common command line options

All tools support the following command line options.

* `-h`, `--help`: Show this help message and exit.
* `-V`, `--version`: Print version information and exit.
* `-v`, `--verbose`: Print out extra information about what the tool is doing.
* `-x`, `--very-verbose`: Print out even more information about what the tool is doing.
* `--debug`: Sets all loggers to DEBUG level.
* `--trace`: Sets all loggers to TRACE level. ⚠️ WARNING: this setting will leak tokens used for HTTP authentication \(eg. the GitLab token\) to the logs, use with caution. ⚠️

Without any of the verbosity options the tool prints only what it did, plus warnings and errors.
The options `--verbose` and `--very-verbose` add detail about what the tool itself is doing.
The options `--debug` and `--trace` do the same for the libraries the tool is built with, which is where the HTTP requests and the SSH connections show up.

Long options can be abbreviated as long as the abbreviation is not ambiguous \(eg. `--recurse` for `--recurse-submodules`\), and the values of options with a fixed set of valid values are case-insensitive \(eg. `--clone-protocol=https`\).

## Configuration

Besides command line options, the tools are configured through environment variables.

| Variable | Used by | Purpose | Default |
| :--- | :--- | :--- | :--- |
| `GITLAB_URL` | `devex gitlab` | URL of the GitLab installation. | `https://gitlab.com` |
| `GITLAB_TOKEN` | `devex gitlab` | Token for the GitLab API, also used as the password when cloning via `HTTPS`. | none |
| `GITHUB_URL` | `devex github` | URL of the GitHub API. | `https://api.github.com` |
| `GITHUB_TOKEN` | `devex github` | Token for the GitHub API, also used as the password when cloning via `HTTPS`. | none |
| `SSH_AUTH_SOCK` | clone commands | Socket of the SSH agent to get keys from when cloning via `SSH`. | none |
| `TERRAFORM_COMMAND` | `devex terraform` | The terraform binary, or a wrapper for it, to execute. | `terraform` |
| `TERRAFORM_SECRETS` | `devex terraform` | Comma separated list of resource types that are considered secrets. | `aws_iam_access_key,tls_private_key` |
