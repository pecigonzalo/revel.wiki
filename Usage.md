This document will guide on using Revel for on a basic scenario and connecting with VSCode remote hosts.

> Revel commands require a valid AWS configuration. 

## Creating a machine configuration

Create a configuration for your development machine in `~/.revel.yml`. Going forward, add `-c ~/.revel.yml` to make Revel this configuration.

```yaml
default:
  name: "default"
  description: "Ubuntu+Nix remote development machine"
  ami: ami-05e155ca52886ffe4 # Ubuntu
  user: ubuntu
  size: "t3.micro"
  disk:
    size: 10
    type: "IO1"
  init:
    - run: sh <(curl -L https://nixos.org/nix/install) --daemon
    - run: /nix/var/nix/profiles/default/bin/nix-channel --add https://github.com/nix-community/home-manager/archive/master.tar.gz home-manager
    - run: /nix/var/nix/profiles/default/bin/nix-channel --update
    - run: echo 'export NIX_PATH=$HOME/.nix-defexpr/channels:/nix/var/nix/profiles/per-user/root/channels${NIX_PATH:+:$NIX_PATH}' >> ~/.bashrc
    - files:
      - ~/.ssh/config:~/.ssh/config
```

### Init

The init section of your configuration defines a set of commands to run with `revel provision`. These commands should run only once to initially provision your instance.

It supports two types of parameters:

**run**

Executes arbitrary commands

```yaml
init:
  - run: echo "foo bar"
```

**files**

Takes a list of files or folders to synchronize to the host using `rsync`. It takes a colon delimited source and destination as `source:destination`.

```yaml
init:
  - files:
    - ~/.ssh/config:~/.ssh/config
    - ~/.zshrc:~/.zshrc
```

## Create a Revel host

`revel create`

## Provision the Revel host

`revel provision`

## Configure SSH for VSCode usage

VSCode reads the list of available hosts from SSH config by default. Revel provides a command to automatically configure or output a valid SSH configuration for your host.

Running `revel ssh-config` will automatically write the required SSH configuration to `~/.ssh/revel.config`. You can optionally use the `--print` flag to output the configuration to STDOUT, you use this to pipe this a SSH configuration file of your choice.

> In order to make SSH read this configuration, you might need to add `Include revel.config` (or `Include *.config`) to your `~/.ssh/config`.

Once the host is setup, you should be able to see the host in VSCode remote hosts.

## Connecting with VSCode remote hosts

In VS Code, select `Remote-SSH: Connect to Host...` from the Command Palette (F1, ⇧⌘P) and select your Revel host from the list. By default. 
Revel hosts should appear as `<name>.revel`.

:tada: You are now working on a Revel host!

_For more information on using VSCode Remote Hosts, please check the upstream [docs](https://code.visualstudio.com/docs/remote/ssh)_

## SSH to a Revel host

`revel ssh`

## Refresh Revel host information

`revel refresh`

