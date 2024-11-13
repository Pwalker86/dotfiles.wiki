## various dependencies to get init.vim to work correctly
_Will add to this as I remember the things I forgot to document_

* Install GithubCLI [https://github.com/cli/cli] (https://github.com/cli/cli) and authenticate account [https://cli.github.com/manual/](gh auth login)
* Install Neovim: [https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package](https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package)
* Install vim-plug: [https://github.com/junegunn/vim-plug](https://github.com/junegunn/vim-plug) - vim plugin manager.
* Before you install copilot chat, run :Copilot setup for authentication. Then proceed you can uncomment the copilot chat plugin and it's dependencies, as well as the lua setup script at the bottom of the file.
* Install github copilot chat and dependencies: [https://github.com/CopilotC-Nvim/CopilotChat.nvim](https://github.com/CopilotC-Nvim/CopilotChat.nvim)
* Install fd: [https://github.com/sharkdp/fd](https://github.com/sharkdp/fd) - Finder for FZF
_If on Linux, you'll need to symlink the package so that you can use fd like in the docs. There are details on fd's installation page. If you don't want to do this, change the command in init.vim to fd_find_

* Install delta: [https://github.com/dandavison/delta](https://github.com/dandavison/delta) - syntax highlighter for git diff
* Install Ripgrep: [https://github.com/BurntSushi/ripgrep?tab=readme-ov-file#installation](https://github.com/BurntSushi/ripgrep?tab=readme-ov-file#installation) - search tool
* Install Ag: [https://github.com/ggreer/the_silver_searcher](https://github.com/ggreer/the_silver_searcher) - search tool
* Install Solargraph gem: [https://github.com/neoclide/coc-solargraph](https://github.com/neoclide/coc-solargraph) - Ruby language server
* Install Nodejs: [https://nodejs.org/en/learn/getting-started/how-to-install-nodejs](https://nodejs.org/en/learn/getting-started/how-to-install-nodejs) - nodejs, obviously

