```sh
apk add --no-cache \
        ack \
        curl \
        ctags \
        fzf \
        git \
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

pip3 install pynvim git-plus

apk del gcc python3-dev libc-dev

wget https://github.com/gokcehan/lf/releases/download/r14/lf-linux-amd64.tar.gz && \
tar -xf lf-linux-amd64.tar.gz && \
mv lf /usr/bin && \
rm -rf lf-linux-amd64.tar.gz

wget https://github.com/facebook/PathPicker/releases/download/0.8.2/fpp.0.8.2.tar.gz && \
tar -xf fpp.0.8.2.tar.gz && \
mv fpp src /usr/bin/ && \
rm -rf fpp.0.8.2.tar.gz

export USER=root
export SHELL=/bin/zsh
```