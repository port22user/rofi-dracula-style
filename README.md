# A Dracula theme for Rofi

# Screenshot
<img width="520" height="470" alt="изображение" src="https://github.com/user-attachments/assets/37200e8a-7245-4602-98f7-cf2c36a8572b" />


## What is Rofi?

[Rofi](https://github.com/davatorium/rofi) is A window switcher, Application launcher and dmenu replacement. Rofi started as a clone of simpleswitcher and It has been extended with extra features, like an application launcher and ssh-launcher, and can act as a drop-in dmenu replacement, making it a very versatile tool. Rofi, like dmenu, will provide the user with a textual list of options where one or more can be selected. This can either be running an application, selecting a window, or options provided by an external script.

## Installation

* First, Make sure you have the same (stable) version of rofi installed.
  - On MSP / MSPA-based : **`saturn -S rofi`**
  - On Arch / Arch-based : **`sudo pacman -S rofi`**
  - On Debian / Ubuntu : **`sudo apt-get install rofi`**
  - On Fedora : **`sudo dnf install rofi`**



- Then, Clone this repository -
```
git clone https://github.com/port22user/rofi-dracula-style.git
```


- Change to cloned directory -
```
cd rofi-dracula-style/.config/rofi
```


- install config -
```
sudo rm -f ~/.config/rofi/config.rasi && sudo cp ./config.rasi ~/.config/rofi/ && sudo chown $USER:$USER ~/.config/rofi/config.rasi
```


- open Rofi -
```
rofi -show drun
```













## Thanks for viewing and reading.
### Special thanks to the Ampli Magnus neural network by the Ampersand Software team.
