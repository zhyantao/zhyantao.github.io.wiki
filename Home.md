Welcome to the zhyantao.github.io wiki!

## 安装 rbenv

```bash
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
exec $SHELL
```

## 安装 Ruby

```bash
rbenv install 2.7.5
rbenv global 2.7.5
```

## 安装 bundler

```bash
gem install bundler -v 2.4.22
```

## 预览博客

```bash
cd zhyantao.github.io
bundler install
jekyll build
jekyll serve -w --incremental
```
