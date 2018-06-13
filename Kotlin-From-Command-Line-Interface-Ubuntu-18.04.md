SDKMAN!

An easier way to install Kotlin on UNIX based systems such as OS X, Linux, Cygwin, FreeBSD and Solaris is by using SDKMAN!. Simply run the following in a terminal and follow any instructions:

`   $ sudo apt install curl `

`   $ curl -s https://get.sdkman.io | bash`

`   $ source "$HOME/.sdkman/bin/sdkman-init.sh"`

Lastly, run the following code snippet to ensure that installation succeeded:

`   $ sdk version`

If all went well, the version should be displayed. Something like:

  **sdkman 5.0.0+51**

Next open a new terminal and install Kotlin with:

 `  $ sdk install kotlin`
