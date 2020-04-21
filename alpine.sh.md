```sh
apk add --no-cache \
        ack \
        curl \
        ctags \
        fzf \
        jq \
        ncdu \
        neovim \
        nodejs \
        npm \
        python3 \
        tig \
        tmux \
        tree \
        zsh \
        zsh-vcs

apk add --no-cache gcc python3-dev libc-dev

pip3 install pynvim
pip3 install git-plus

apk del gcc python3-dev libc-dev

rm -rf /var/cache/apk/
```