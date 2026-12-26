# fish-abbreviation-tips

A Fish 4 fork of [gazorby/fish-abbreviation-tips](https://github.com/gazorby/fish-abbreviation-tips).
After you run a command, Fish reminds you of a shortcut you already defined.

```console
> git status --short
💡 gst => git status
```

In this example, `gst` expands to `git status`. If you also have a shortcut for
`git status --short`, that one wins. Using a shortcut yourself silences the reminder.

## Try it

From this checkout, start a new interactive Fish session with the plugin loaded.
Exit the session to return to your usual shell.

```sh
fish -i -C 'set -p fish_function_path "$PWD/functions"; source conf.d/abbr_tips.fish'
```

For a quick demo, run `abbr -a hi 'echo hello'`, then type `echo hello world`.
Run `hi world` to see how Fish expands the abbreviation.

## Install

With [Fisher](https://github.com/jorgebucaran/fisher), remove the upstream plugin
first if you have it installed. Both versions use the same filenames.

```fish
fisher install jjangga0214/fish-abbreviation-tips
```

For a manual installation, put `conf.d/abbr_tips.fish` and the three files in
`functions/` in the matching directories under `~/.config/fish/`. Start a new
Fish session. Tested on Fish 4.10.

## How it works

- The first ordinary command builds an index using the current shell's definitions.
  The index stays in memory for this session and is never exported to child processes.
- Commands starting with `abbr`, `alias`, `functions` or `source` refresh the index.
  Run `__abbr_tips_init` to refresh after indirect changes.
- Exact matches have priority. Otherwise the plugin tries successively shorter
  prefixes of up to 16 space-separated words. For duplicates it uses the first
  match in Fish's listing, with abbreviations before aliases.
- Only literal abbreviations that can start a command are indexed. Regex,
  function, cursor and command-scoped abbreviations are skipped. Alias discovery
  skips the `fish_` and `__fish_` namespaces to avoid loading Fish's built-in helpers.
- Space, Enter and Ctrl-J bindings track expansion in default and insert modes.
  Existing custom bindings take priority, so a shortcut expanded by a custom
  binding may still trigger a reminder.

## Customize

Set these in `config.fish` or interactively. All are optional.

```fish
# The default template. Backslash escapes apply only to the template.
set -g ABBR_TIPS_PROMPT "\n💡 \e[1m{{ .abbr }}\e[0m => {{ .cmd }}"

# Allow abbreviation tips when git is a wrapper function.
set -g ABBR_TIPS_ALIAS_WHITELIST git

# Replace prefix matching with ordered patterns. Use capture group 1.
set -g ABBR_TIPS_REGEXES '^command (git status)(?: |$)' '^(git [^ ]+) '
```

Use `set -g ABBR_TIPS_REGEXES` with no values for exact matches only.
Erase the variable to restore prefix matching.

## Test

```sh
fish --no-config tests/run.fish
```

The suite runs the checkout in a temporary home. It needs no plugin manager.

## 💭 Inspiration

Inspired by [zsh-fast-alias-tips](https://github.com/sei40kr/zsh-fast-alias-tips) and [alias-tips](https://github.com/djui/alias-tips) zsh plugins

## 📝 License

[MIT](https://github.com/Gazorby/fish-abbreviation-tips/blob/master/LICENSE)
