# Developer productivity <!-- omit in toc -->

Table of contents

- [Fonts](#fonts)
  - [Monospace fonts](#monospace-fonts)
- [Nerd Fonts](#nerd-fonts)
- [Terminal](#terminal)
  - [Plugins](#plugins)
- [Git](#git)
- [Editors](#editors)
- [The soft parts](#the-soft-parts)

## Fonts

### Monospace fonts

Ensure consistent character width and improve code readability

- [Monaspace](https://monaspace.githubnext.com/)

![font-styles](./github-monospace.png)

![font-styles](./github-ligature.png)

- [Fira Code](https://github.com/tonsky/FiraCode)

![font-styles](https://github.com/tonsky/FiraCode/raw/master/extras/logo.svg)

- [JetBrains Mono](https://www.jetbrains.com/lp/mono)

![font-styles](./jet-brains-mono.png)

- [Vercel – Geist](https://github.com/vercel/geist-font)

![font-styles](./vercel-geist.png)

## Nerd fonts

Bundle with glyphs (icons) for a better terminal experience

- [Nerd Fonts](https://www.nerdfonts.com)

## Terminal

Modern terminals offer syntax highlighting, split panes, clipboard integration, and command autocompletion

- [ghostty](https://ghostty.org)
- [Tmux](https://github.com/tmux/tmux/wiki)
- [iTerm2](https://iterm2.com)
- [Warp](https://www.warp.dev) – Can split panes
  - Command + D (split horizontally)
  - Command + Shift + D (split vertically)
  - Command + Option + navigation (<>^v) (move across panes)
  - Expand aliases as you type
- [zsh](https://www.zsh.org) – Original, fast
  - Command + T (create tabs)
  - Command + Shift + [ or ] (move across tabs)

### Plugins

- [bat](https://github.com/sharkdp/bat) - replace `cat`
- `cal`
- [fzf](https://github.com/junegunn/fzf)
- [krew](../how-we-operate/kubernetes-admin.md)
- [oh-my-zsh](https://ohmyz.sh)
- [powerlevel10k](https://github.com/romkatv/powerlevel10k)
- [tree](https://en.wikipedia.org/wiki/Tree_(command))
- [zoxide](https://github.com/ajeetdsouza/zoxide)
- [zsh-completions](https://github.com/zsh-users/zsh-completions)

```bash
source ~/.zshrc

alias j="z" # zoxide
alias ji="zi" # zoxide
```

```bash
code $(ji)
code $(fzf)
```

## Git

- See [GitHub](../how-we-develop/github.md) and [Git workflow](../how-we-develop/git-workflow.md)

- [Oh My Zsh Git cheat sheet](https://kapeli.com/cheat_sheets/Oh-My-Zsh_Git.docset/Contents/Resources/Documents/index)

## Editors

- [Vim](https://www.vim.org)
- [Neovim](https://neovim.io)

  ```bash
  vimtutor
  ```

- [Visual Studio Code](../what-we-use/vs-code.md)

## The soft parts

- [So you want to be a wizard](https://wizardzines.com/zines/wizard)
- [The Pocket Guide to Debugging](https://wizardzines.com/zines/debugging-guide)
