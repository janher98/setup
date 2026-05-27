# setup
This Readme has a bunch of 


## Installation
### .bashrc modificaiton 
add this to the end of the .bashrc:
```
alias cat='batcat'
alias find='fd'
alias l='eza -la --hyperlink --git --git-repos --header'
alias ll='eza -laRT --hyperlink --git --git-repos --header'
alias du='ncdu'
```
### Ubuntu/Debian-based
```bash
sudo apt-get install bat eza fdclone fzf ncdu btop
sudo snap install yazi --classic
```

