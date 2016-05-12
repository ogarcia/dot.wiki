# .dot

My dot files for Linux, Linux embedded and Mac OS machines.

## How to install

To install _.dot_ you only need clone it and make symlinks from your configuration home files to _.dot_ home files. This tiny scripts can make it for you.

### Linux

```bash
git clone -b linux https://github.com/ogarcia/dot.git ~/.dot && \
curl -Ls http://bit.ly/1zK4ZDi -o ~/.dot/.git/hooks/post-commit && \
chmod +x ~/.dot/.git/hooks/post-commit && \
cd ~/.dot && .git/hooks/post-commit && cd && source .bashrc
```

### Embedded Linux

```bash
git clone -b embedded https://github.com/ogarcia/dot.git ~/.dot && \
curl -Ls http://bit.ly/1zK4ZDi -o ~/.dot/.git/hooks/post-commit && \
chmod +x ~/.dot/.git/hooks/post-commit && \
cd ~/.dot && .git/hooks/post-commit && cd && source .bashrc
```

### Mac OS

```bash
git clone -b mac https://github.com/ogarcia/dot.git ~/.dot && \
curl -Ls http://bit.ly/1zK4ZDi -o ~/.dot/.git/hooks/post-commit && \
chmod +x ~/.dot/.git/hooks/post-commit && \
cd ~/.dot && .git/hooks/post-commit && cd && source .bashrc
```

## Configuring private_auto.d

You can configure a _private_auto.d_ directory for your private config and, if you wish, track it in your own git repo. Simply make the following directories and put your scripts inside.

```bash
mkdir -p ~/.dot/bash/private_auto.d
mkdir -p ~/.dot/zsh/private_auto.d
```

## Configuring local_auto.d

You can configure a _local_auto.d_ directory for local machine config (that not be controlled by git). Simply make the following directories and put your scripts inside.

```bash
mkdir -p ~/.dot/bash/local_auto.d
mkdir -p ~/.dot/zsh/local_auto.d
```

## Set locales

If you wish you can set a locale configuration in _local_auto.d_ for your user.

```bash
echo 'export LANG="es_ES.UTF-8"' | \
tee ~/.dot/bash/local_auto.d/locale.bash ~/.dot/zsh/local_auto.d/locale.zsh
```

## Configuring local vimrc

You can configure a _~/.vimrc.local_ (for vim) or _~/.config/nvim/local.vim_ (for neovim) with your own vim config directives. This file is sourcered at end of _.vimrc_. It's useful for have configuration lines for a particular machine or for overwrite the user, email and license global variables as in following sample.

```bash
echo '
let g:user    = "Billy Bookcase"
let g:email   = "billy@mandy.email"
let g:license = "WTFPL"
' >> ~/.vimrc.local
```