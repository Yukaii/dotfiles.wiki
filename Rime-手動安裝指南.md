## 手動編譯 Squirrel 輸入法

- 安裝 XCode、Homebrew
- https://github.com/rime/squirrel/issues/152

```bash
brew install cmake
brew install git
brew install boost

cd ~
git clone --recursive https://github.com/rime/squirrel.git
cd squirrel
make deps
make
sudo make install
```

## 設定其它中文輸入法

- 先安裝東風破（https://github.com/rime/plum）
- 還有 Emoji（https://github.com/rime/rime-emoji）

```bash
bash rime-install bopomofo terra-pinyin
bash rime-install emoji
```

最後用 stow 來還原設定值

```bash
stow rime
```