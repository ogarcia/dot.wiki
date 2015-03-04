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