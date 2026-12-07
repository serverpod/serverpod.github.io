# scloud completion

https://docs.serverpod.dev/cloud/reference/cli/commands/completion

As an `scloud` user, you can enable command line completion in most shells.

Two completion tools are supported: Completely and Carapace.

Completely is easier to set up for the end user, but only has direct support for bash and zsh. See [Completely on GitHub](https://github.com/bashly-framework/completely).

Carapace supports nearly all shells but requires the end user to install the Carapace tool. See the [Carapace docs](https://carapace.sh/).

## Installing completion

### Bash with Completely

Run:

```sh
scloud completion install -t completely
```

This will write the completions script to this location, where bash picks it up
automatically on start:
`~/.local/share/bash-completion/completions/scloud.bash`

In order to update the completions in the current bash shell, run:

```sh
exec bash
```

### Zsh with Completely

Run the same as for bash:

```sh
scloud completion install -t completely
```

Then set up bash completions for your Zsh:

If you use Oh-My-Zsh, bash completions are already enabled.
Otherwise, enable them by adding the following to your `~/.zshrc`
(if not already present):

```sh
autoload -Uz +X compinit && compinit
autoload -Uz +X bashcompinit && bashcompinit
```

Then, enable `scloud` completions by adding this line to your `~/.zshrc`
(for all setups, including Oh-My-Zsh):

```sh
source ~/.local/share/bash-completion/completions/scloud.bash
```

### Nearly all shells with Carapace

Carapace supports nearly all shells but requires the end user to install the Carapace tool. See the [Carapace docs](https://carapace.sh/).

#### Prerequisites

To install Carapace on macOS:

```sh
brew install carapace
```

For other environments, see the [Carapace install guide](https://carapace-sh.github.io/carapace-bin/install.html).

#### Enable Carapace completion for scloud

Run the following once for the current shell,
or add to your shell startup script:

Bash:

```bash
scloud completion install -t carapace
source <(carapace scloud)
```

Zsh:

```zsh
scloud completion install -t carapace
zstyle ':completion:*' format $'\e[2;37mCompleting %d\e[m'
source <(carapace scloud)
```

For other shells, see the [Carapace setup guide](https://carapace-sh.github.io/carapace-bin/setup.html).

## Usage

```console
Generate a shell completion script.

The script needs to be installed only once: it asks scloud for the completion alternatives, so it
keeps up automatically when scloud is updated.

To install it, run "scloud completion install".

Manual installation:
  Bash:        source <(scloud completion --shell bash)  # in ~/.bashrc
  Zsh:         source <(scloud completion --shell zsh)  # in ~/.zshrc, after compinit
  Fish:        scloud completion --shell fish > ~/.config/fish/completions/scloud.fish
  PowerShell:  scloud completion --shell powershell | Out-String | Invoke-Expression  # in $PROFILE
  Carapace:    scloud completion --shell carapace > ~/.config/carapace/specs/scloud.yaml

For a wrapper script with name <name>, generate or install the script with "--command <name>".

Usage: scloud completion [--shell=<shell>] [--command=<command>] <subcommand> [arguments]
   or: scloud completion [--shell=<shell>] [--command=<command>]

Persistent options:
--shell      The shell to generate the completion script for. Detected from the shell the command is
             run from if not given.
             values: [bash, zsh, fish, powershell, carapace]
--command    Complete this command name instead, e.g. a wrapper script that forwards to the
             executable with the same commands and options. The completion requests are sent to the
             executable directly.

Options:
-h, --help    Print this usage information.

Available subcommands:
  install   Install the shell completion script for the current user.

Run "scloud help" to see global options.

```

### Sub commands

#### `install`

```console
Install the shell completion script for the current user.

Prints the changes it makes: the script is saved where the shell (or bash-completion, or Carapace)
looks for it, and for Bash, Zsh and PowerShell a line that loads it is added to the startup file of
the shell. Installing again updates the script.

Usage: scloud completion install [--dry-run]

Options:
-h, --help    Print this usage information.
--dry-run     Print what the installation does without doing it.
              (defaults to "false")

Run "scloud help" to see global options.

```
