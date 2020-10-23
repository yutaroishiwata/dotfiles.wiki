## Application
- **iTerm**
- **Mac Vim** - Text editor
- **Noto** - note taking app
- **Spark** - mailer
- **Sketch** - UI design
- **Figma** - UI design
- **X code** - IDE for IOS app development
- **VS code** - Text editor
- **Spotify** - Music streaming service
- **Capture one** - photo editor
- **Clipy**  - snippet tool
- **Magnet** - Organize workspace
- **SF Symbols** 
- **RightFont5** - font manager
- **DeepL**
- **1Passwords** - Password manager
- **Google chrome** - browser
- **Processing IDE**
- **Aruduino IDE**
## 情報、ファイル管理
### Memo
Noto
### Account management
1Passwords
### Schedule management
Calendar
### ToDo management
Remainder

## Settings
キーボード/入力ソース 日本語 のみに変更
キーボード/入力ソース Caps Lockの動作：オンの時に「英字」を入力
キーのリピート最速
リピート入力認識までの時間最速
Command二回押しでClipy起動
F1、F2などのキーを標準のファンクションキーとして使用にチェック
ファイアーウォール：オンにする
Apple WatchでMac のロックを解除でみるように変更
Caps Lockを英字、ローマ字切り替えに割り当て
ドットから始まるファイルを表示するように変更
表示
defaults write com.apple.finder AppleShowAllFiles true
killall Finder
非表示
defaults write com.apple.finder AppleShowAllFiles false
killall Finder
CLIでインストール
Homebrew（パケージ管理システム）
```
/usr/bin/ruby -e "$(curl `-fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
brew cask search <パッケージ名>`
brew cask install <パッケージ名>`
```
インストールパッケージ
```
brew install tree
Node.js（Nodebrew からインストール）
$ nodebrew ls-remote
$ nodebrew install-binary v8.1.4
$ nodebrew use v8.1.4
```
Gulp
```
npm install gulp-cli -g
npm install gulp -D
touch gulpfile.js
gulp --help
```