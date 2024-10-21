## Applications
### Productivity
- **[Spark2](https://apps.apple.com/app/spark-email-app-by-readdle/id1176895641)** - Email client
- **1Password** - Password manager
- **Habitify**
### Messaging
- **Slack**
- **Zoom**
- **Messenger**
- **Discord**
- **LINE**
### Code
- **[iTerm2](https://iterm2.com)** - Amaizing terminal
- **[Mac Vim](https://github.com/macvim-dev/macvim)** - Text editor
- **Xcode** - IDE for MacOS
- **Visual Studio Code** - Code editor
- **[Processing](https://processing.org/download/)**  - IDE for Processing
- **[Aruduino](https://www.arduino.cc/en/main/software)** - IDE for Aruduino
### Design
- **Sketch** - UI design
- **Figma** - UI design
- **Fusion 360** - CAD
- **RightFont5** - Font manager
- **SF Symbols** 
### Writing
- **Noto** - Note taking app
- **Everlog** - Journaling
### Images
- **Capture one** - Photo editor
### Utilities
- **[Clipy](https://github.com/Clipy/Clipy)**  - Snippet tool
- **[Magnet](https://magnet.crowdcafe.com)** - Organize workspace
- **[MonitorControl](https://github.com/MonitorControl/MonitorControl#readme)** - Control display brightness & volume
- **[AppCleaner](https://freemacsoft.net/appcleaner/)**
- **[MeetingBar](https://github.com/leits/MeetingBar)**
- **[Finicky](https://github.com/johnste/finicky)**
### Browsers
- **Google chrome** - Browser
### Archived
- ~~**PDF Expert**~~
- ~~**DeepL** - Translation~~
- ~~**Spotify** - Music streaming service~~
- ~~**Origami**~~

## System Preference
#### Sync files via iCloud Drive
- AppleID > iCloud > iCloud Drive > Options > ✅ Desktop & Documents Folders

#### Add keyboard source
- Keyboard > Input Sources > ➕ > Japanese - Romaji

#### Change keyboard type key
- Keyboard > Input Sources > ✅ Use the Caps Lock key to switch to and from Romaji

#### Key repeat fastest
- Keyboard > keyboard > Key Repeat

#### Delay until repeat shortest
- Keyboard > keyboard > Delay Until Repeat

#### Use standard function keys
- Keyboard > keyboard > ✅ Use F1, F2, etc. as standard function keys

#### ON Firewall
- Privacy & Security > Firewall > Turn On Firewall

#### Unlock Mac with Apple Watch
- Privacy & Security > ✅ Use your Apple Watch to unlock apps and your Mac

#### Allow 'Clipy' access to input monitoring
- Privacy & Security > Input Monitoring > Add 'Clipy'

#### Change tap to click
- Trackpad > Turn on 'Tap to click'

#### Tracking speed fastest
- Trackpad > Tracking speed

#### Disable built-in window resizing (Using [Magnet](https://magnet.crowdcafe.com))
- Desktop & Dock > Windows > Tile by dragging windows to screen edges

## Development
#### [Install Homebrew](https://brew.sh)
```bash
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" 
```
#### [Install Tmux](https://linuxize.com/post/getting-started-with-tmux/)
```bash
$ brew install tmux 
```
#### [Install neovim](https://neovim.io)
```bash
$ brew install neovim
```
#### [Install rvm](https://github.com/rvm/rvm)
```bash
$ \curl -sSL https://get.rvm.io | bash -s stable --ruby
```
#### [Install pyenv](https://github.com/pyenv/pyenv)
```bash
$ brew install pyenv
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
$ echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
$ echo 'eval "$(pyenv init -)"' >> ~/.zshrc
```
#### [Install Node.js with nodenv](https://github.com/nodenv/nodenv)
```bash
$ brew install nodenv
$ echo 'eval "$(nodenv init -)"' >> ~/.zshrc
$ nodenv install -l
$ nodenv install <THE-VERSION-YOU-WANT>
```
#### <s>[Install Gulp CLI](https://gulpjs.com/docs/en/getting-started/quick-start/)</s>
```bash
$ npm install --global gulp-cli
```

## Misc
#### Clipy settings
Privacy & Security > Input Monitoring > + (Add Clipy)
- Clipy > Prefarence > Shortcuts > main : `command double tap`
- Clipy > Prefarence > Shortcuts > History : `Shift + Command + H`
- Clipy > Prefarence > Shortcuts > Snippets : `Shift + Command + S`


<h2><s>M1 Homebrew setup</s></h2>

```sh
sudo mkdir /opt/homebrew
sudo chown $USER /opt/homebrew
curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C /opt/homebrew
```