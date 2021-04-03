Please note that the installation is still work in progress.

# Compilation Prerequesites

For the compilation, [cross](https://github.com/rust-embedded/cross) is needed. Plese follow their installation instructions.

# Compilation

Run `cross build --target=aarch64-unknown-linux-gnu --release` in this repositories root.
This will take a while.

# Installation Prerequesites

The method used here will require the `scp` command. 
It is installed on almost every linux distribution.

You will also need to be sure you can access your PinePhone using `ssh`.
Please enable the `ssh` server on the PinePhone using `sudo systemctl start sshd` in the command line.

# Installation
These instructions use the generic user `user` on your PinePhone with the IP-address `192.168.1.234`.
You can find these values by running `whoami` and `ip a` on the PinePhone.
Please replace all occurences of `user` and `192.168.1.123` with your values.

To install the application, follow these steps:

- Edit `tvtoday.desktop` and replace `alarm` with `user` in the line starting with `Exec`.
- Create the folder `~/.local/share/applications` on your Pinephone by running `mkdir -p ~/.local/share/applications`
- Create the folder `~/.local/bin` on your Pinephone by running `mkdir -p ~/.local/bin`
- Copy the desktop file to your Pinephone by running `scp tvtoday.desktop user@192.168.1.234:/home/user/.local/share/applications`
- Copy the compiled file th your Pinephone by running `scp target/aarch64-unknown-linux-gnu/release/tvtoday user@192.168.1.234:/home/user/.local/bin`

The application should now be installed on your Pinephone. 
If no icon for the application shows up in your application drawer, restart the phone.