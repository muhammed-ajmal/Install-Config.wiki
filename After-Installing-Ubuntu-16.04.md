# 11 things to do after installing ubuntu 16.04 Long term support OS 

## Command List: 

### 1. Remove translation entries in apt to speed up updates 

`sudo gedit /etc/apt/apt.conf.d/00aptitude` 

add the line below to the file

`Acquire::Languages "none";`

### 2. Check and install updates

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get dist-upgrade`

### 3. Install unity tweak tool 

`sudo apt-get install unity-tweak-tool`

### 4. Tweak ubuntu look and feel 
Numix: 

`sudo add-apt-repository ppa:numix/ppa `

`sudo apt-get update `

`sudo apt-get install numix-gtk-theme numix-icon-theme-circle `

Arc:

`sudo sh -c "echo 'deb http://download.opensuse.org/repositories/home:/Horst3180/xUbuntu_16.04/ /' > /etc/apt/sources.list.d/home:Horst3180.list"`

`sudo apt-get update`

`sudo apt-get install arc-theme`

> https://software.opensuse.org/download.html?project=home%3AHorst3180&package=arc-theme
> error fix https://askubuntu.com/questions/923451/ubuntu-16-04-apt-get-update-keyexpired

### 5. Install media codecs 

`sudo apt-get install ubuntu-restricted-extras`

### 1. GNOME Desktop Enter following commands
 
`sudo apt-get install gnome-shell ubuntu-gnome-desktop `

2. When prompted, select the login manager of choice (LightDM is the default Unity manager and GDM is the GNOME default — either will work). 

> for enabling minimize,maximize buttons of a window https://askubuntu.com/questions/651347/how-to-bring-back-minimize-and-maximize-buttons-in-gnome-3

