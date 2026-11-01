## Install

In Claude Code, type:

```
/plugin install clawd-rtl --marketplace itsomidho/claude-plugins
```

Answer `y` to add the marketplace if asked, then choose a scope. From a shell:

```
claude plugin install clawd-rtl --marketplace itsomidho/claude-plugins
```

In the desktop app, where `/plugin` does not run: click **+** next to the prompt box, then **Plugins**, **Add marketplace** with `itsomidho/claude-plugins`, then **Add plugin**.

The [`itsomidho` marketplace](https://github.com/itsomidho/claude-plugins) lists every [clawd plugin](#the-clawd-family); each works on its own.

## Requirements

clawd-rtl is made for VTE terminals (Guake, GNOME Terminal, Tilix, Terminator), which join Persian and Arabic letters and turn each right-to-left run themselves.

**The quick way:** [`extras/setup.sh`](https://github.com/itsomidho/clawd-rtl/blob/main/extras/setup.sh) does all of it on Linux: installs or updates the plugin, installs Vazir Code and makes it the fallback for your terminal's font (Guake's or GNOME Terminal's), and for fish adds the wrapper below and turns on direction detection in the shell. It checks before each step, so it is safe to run again, and backs up any file it changes (`<file>.bak-clawd-rtl`):

```
curl -fsSLo /tmp/clawd-rtl-setup.sh https://raw.githubusercontent.com/itsomidho/clawd-rtl/main/extras/setup.sh
bash /tmp/clawd-rtl-setup.sh            # or --no-shell to leave fish alone
```

Or by hand, two things make it look right:

**1. A monospaced Persian font.** Without one, letters fall back to a font that does not fit the terminal's cells and show with gaps between them. [Vazir Code](https://github.com/rastikerdar/vazir-code-font) is made for terminals. Install it, then make it the fallback for your terminal font in `~/.config/fontconfig/fonts.conf` (replace `FiraCode Nerd Font` with the font your terminal uses):

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <alias binding="strong">
    <family>FiraCode Nerd Font</family>
    <prefer>
      <family>FiraCode Nerd Font</family>
      <family>Vazir Code</family>
    </prefer>
  </alias>
</fontconfig>
```

Run `fc-cache -f` and restart the terminal (quit it fully; a new tab is not enough).

**2. The terminal's own direction detection off while Claude Code runs.** If you turned it on (`printf '\e[?2501h'`, so shell lines starting with Persian read right to left), the terminal flips each whole row, side panel included. For fish, [`extras/claude.fish`](https://github.com/itsomidho/clawd-rtl/blob/main/extras/claude.fish) turns it off while `claude` runs and back on after; copy it to `~/.config/fish/functions/`. If you never turned it on, there is nothing to do.

## Update

```
claude plugin marketplace update itsomidho
claude plugin update clawd-rtl@itsomidho
```

Then run `/reload-plugins`, or restart Claude Code.

## Uninstall

```
claude plugin uninstall clawd-rtl@itsomidho
```

## Run a working copy

Start Claude Code with `claude --plugin-dir /path/to/clawd-rtl` to run a checkout instead of the installed copy; edits reload when a turn ends. Disable the installed copy with `/plugin` meanwhile, or both load.

## Install problems

**`Host key verification failed` on install or update.** Claude Code fetched the plugin from GitHub over SSH, and this machine has no SSH key for GitHub. Either add one (`ssh-keygen -t ed25519`, add it to your GitHub account, then `ssh -T git@github.com` once to accept GitHub's host key), or have git use HTTPS for GitHub:

```
git config --global url."https://github.com/".insteadOf git@github.com:
```

Installing from a shell (`claude plugin install …`) also falls back to HTTPS by itself; updating does not.

**A command is listed twice, or something draws twice.** Two copies of the plugin are loaded, such as the installed one and a working copy started with `--plugin-dir`. Run one: start Claude Code without `--plugin-dir`, or disable the installed copy with `/plugin` while you work on yours.

## The clawd family
| Plugin | |
|---|---|
| [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar/wiki/) | A framed status bar under the prompt: context, usage limits with reset times, git state, MR/PR pipeline status, and Clawd frying an egg while Claude works |
| [clawd-tasks](https://github.com/itsomidho/clawd-tasks/wiki/) | A live task board: Claude's plan, and under each task the steps it took, how long it ran, the files it changed and the agents it started |
| [clawd-guard](https://github.com/itsomidho/clawd-guard/wiki/) | A safety net: stops risky shell commands, writes to secret files and leaked keys before they run |
| [clawd-notify](https://github.com/itsomidho/clawd-notify/wiki/) | Tells you when Claude is done or needs you: a desktop notification, a chime, and optionally a push to your phone |
| [clawd-git](https://github.com/itsomidho/clawd-git/wiki/) | A live git panel beside the conversation: the file tree, changes, colored diffs and the commit graph; marks what Claude changed, stages, commits and asks Claude to review |
| [clawd-logs](https://github.com/itsomidho/clawd-logs/wiki/) | Watches your project's error logs (WordPress debug.log, nginx, any log file): new errors show above the prompt, grouped, with a Fix button, and Claude hears about the ones its own work caused |
| [clawd-debug](https://github.com/itsomidho/clawd-debug/wiki/) | A step debugger beside the conversation: set a breakpoint, let Claude run your code with test data, and step line by line while every variable and line value shows |
| [clawd-rtl](https://github.com/itsomidho/clawd-rtl/wiki/) | Persian, Arabic and Hebrew in the conversation read right to left: Claude's replies and your prompts start on the right of the chat column, with side panels left in place |
