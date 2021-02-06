In `~/.config/alacritty/alacritty.yml`

have this be the only time you set the shell path in the alacritty.yml config file
```yml
shell:
  program: /bin/bash
  args:
    - -c
    - cd ~/Documents && exec bash
```
For the fish users it is important to use --init-command instead of --command:

```yml
shell:
  program: /usr/local/bin/fish
  args:
    - --login
    - --init-command
    - "echo hello"
```