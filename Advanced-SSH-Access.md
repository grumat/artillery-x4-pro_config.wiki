This article complements the [SSH Access](SSH-Access) article by showing how to setup private and public access keys and install them into the firmware, allowing for automated root account access using **WinSCP** or **Putty**.  
These settings are necessary for easier system level tuning of the Operating System.


# Necessary Tools

## PuTTY SSH terminal

Download [PuTTY](https://www.putty.org/) from its [website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). For most users, the **64-bit x86** is the option to go. 

Install it on your PC.


## WinSCP

Download [WinSCP](https://winscp.net/eng/index.php) from its [website](https://winscp.net/eng/downloads.php). 

Install on your PC.


## PuTTYgen

This is part of the PuTTY installation. Just check your startup menu and make sure it is available.

## Pageant

This is part of the PuTTY installation. Just check your startup menu and make sure it is available.

# Private and Public Keys

SSH is a encrypted protocol that offers a two factor way of authentication, that is considered more robust than simple passwords.  
The idea is to setup a key pair which allows one to sign in to a server that *knows* you. 

The concept of the key pair is that one key is a public key, that is stored in the servers *root* user account. The private key contains an unique code that is able to validate the public key. This private key is stored on your PC, only.


## Security advice

The private key is consider part of your secret and requires attention on your side.

It is recommended that the key is stored in a safe place. If your PC uses *Bitlocker* your usually have a good safety. Storing it in USB drives is not recommended. 

The key system offered by SSH allows you to create keys without an additional password, as we will see later. The recommendation is that you use the additional password if you are really concerned about security. This forms a two-factor-security system. If you opt for keys without an additional password then you have a single-factor-security.  

> For the application on a 3D printer, which already uses a well known user/password login, it does not make sense to exaggerate on security measures.


# Generating Private and Public Keys

Now open the **PuTTYgen** application: 

![puttygen.jpg](images/puttygen.jpg)

Click the **[Generate]** button. This changes the dialog to *mouse capture mode*. You should move the mouse randomly on the empty area so that a truly random key is generated: 

![puttygen-mousemove.jpg](images/puttygen-mousemove.jpg)

At the end of the capture mode the tool shows the resulting key:

![puttygen-newkey.jpg](images/puttygen-newkey.jpg)

As you can see on this example, the key contents is quite random.  
Here you have a chance to add a **passphrase** and repeat it, if you want to use the keys in two-factor-security mode.

As previously mentioned, I will not add a passphrase. 

Also, use a proper **Key comment**. I will call my key "**SW-X4**": 

![puttygen-comment.jpg](images/puttygen-comment.jpg)

Now save the public key by pressing **[Save public key]** button. The recommended location is the **.ssh** subfolder on your user home folder, that you have to create if not available: 

![puttygen-save-public.jpg](images/puttygen-save-public.jpg)

I saved with the "**sw-x4.public**" file name.

The same you do with the porivate key by pressing the **[Save private key]** button: 

![puttygen-save-private.jpg](images/puttygen-save-private.jpg)

This time I called it "**sw-x4.ppk**". 

Keep the PuTTYgen open, as we need it for the next topic, where we will install the key.


## Installing the key

Follow the instructions described in the [SSH Access](SSH-Access) article to log in into the `mks` account.

![putty-open-fs8.png](images/putty-open-fs8.png)

As always the password for the `mks` user account is `makerbase`. Below is an example of the initial **ssh** prompt:

![putty-login-fs8.png](images/putty-login-fs8.png)


Enter `root` user by typing:

```sh
sudo -i
cd ~
```

The make sure that the `.ssh` directory exists by typing:
```sh
ls -a
```

If you don't have the `.ssh` directory create it, with the following commands:

```sh
mkdir .ssh
chmod 0700 .ssh
```

Finally enter the `.ssh` directory:

```sh
cd .ssh
```

To install the key select the entire contents of the *Public Key* box, then with a right click, copy it to your clipboard, like in the following example:

![puttygen-copy.jpg](images/puttygen-copy.jpg)

Now type the following keys (lowercase, please) on your PuTTY terminal: **[c]**, **[a]**, **[t]** and the spacebar. Then cick the right  mouse button on the PyTTY terminal to paste the clipboard contents to it.

This should look like this:

TODO:

```sh
cat ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDWjKlvidSCpoNm2JBJnxItZgdAYIOz0buMmhbGzcfUumKAEkWTPDrhxwjhzNVS9a4tPuZ9VXOT8Waaw5mTQwIS8Vljsm3oRDIhMbuOcJe0wCi5ewPUrFz587JyelWM5hS+hCa23FxIt6BUQ7hpBrAndIiYQW14gKqECHpx7OorLWRSaKFntPLJvkKnSFCjX3w6qRerQ5gUYJzgOg00tGmuQNTwayIYOCP+Mfq3ySBpJrvMmm1TNvaRIG3ZbaBRFJnybGH+1hTgVlRrYG8cfCNWahtiSADGiGlztqx/hhd8/jCIjqeGdVdor9xC1VeGanGMiJV4DaW13hbTY3Wcb2SR SW-X4
```

Don't press **[Enter]** for now, because we haven't finished. Complete the line pressing the spacebar and `>> known_hosts`. Now you can finally press **[Enter]**.


> Please note that the key contents varies a lot for each individual case.


# Pageant - The Key Agent

## Loading the Key

# Configuring PuTTY

# Configuring WinSCP

