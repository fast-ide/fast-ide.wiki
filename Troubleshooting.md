1. `Alt-a` don't work in **fzf** menu for iTerm2:
> Cmd+., Profiles, Keys and choose Left option Key acts as: +Esc

https://stackoverflow.com/posts/197092/timeline


2. zsh compinit: insecure directories
```
zsh compinit: insecure directories, run compaudit for list.
Ignore insecure directories and continue [y] or abort compinit [n]? y

$ compaudit | xargs -I % chmod g-w "%"
# https://github.com/ohmyzsh/ohmyzsh/issues/3356#issuecomment-94344463
```