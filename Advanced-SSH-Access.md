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

Now type the following keys (lowercase, please) on your PuTTY terminal: **[e]**, **[c]**, **[h]**, **[o]**, spacebar and **["]**. Then click the right mouse button on the PyTTY terminal to paste the clipboard contents to it.

Don't press **[Enter]** for now, because we haven't finished. Complete the line pressing **["]**, spacebar and `>> authorized_keys`. Now you can finally press **[Enter]**.

This should look like this:

![authorized_keys.jpg](images/authorized_keys.jpg)

> Please note that the key contents varies a lot for each individual case.

To complete the operation ssh imposes exclusive user access on the `authorized_keys` file. For this, type:

```sh
chmod 0600 authorized_keys
```

Now the key is installed in your printer, for the `root` account.


# Configuring PuTTY

Similarly to the setup covered in [SSH Access](SSH-Access) open Putty and add your IP address:

![putty-key1.jpg](images/putty-key1.jpg)

Now open the **Connection** / **Data** tab on the category selection. For the **Auto-login username** type `root`:

![putty-key2.jpg](images/putty-key2.jpg)

>*TODO: Add screen and instructions on how to configure the private key. Path is **Connection** / **SSH** / **Auth** / **Credential***

Return back to the **Session** category and type a name for your session, for example, "`SW-X4 root with key`" (see the first picture). The press the **[Save]** button.

Now you have a session record that records all settings in an internal space.

If you click **[Open]** button Putty should login without asking a password:

![putty-key-authentication.jpg](images/putty-key-authentication.jpg)

> *See the first lines. PuTTY reports that user `root` was used and the authentication was validated using the agent.*


# Configuring WinSCP

WinSCP is a tool that everyone will love, because it is a graphical file explorer that makes it easy to manage files on your printer.

Open WinSCP and click on **[New Site]** option on the left tree:

![images/wincsp-config.jpg](images/winscp-start.jpg)

Please do the following:
- Sselect **SCP** file protocol.
- Fill in the **IP address** of your printer.
- Keep the port number value **22**.
- In the user name box type: **root**.
- Leave the password empty, since we will use the key as authentication method

On my case, the result looks like this:

![images/wincsp-config.jpg](images/wincsp-config.jpg)

Now click on the **[Advanced...]** button. THis opens up a lot of options. We are interested on the **[Authentication]** section, so select it on the left tree.

The single modification you will have to do here is to select your private key. For this click on the **[...]** button at the right of the **Private key file** box. Here you select the private key from the location you have previously saved.

In my setup the result looks like this:

![images/wincsp-config.jpg](images/winscp-advanced.png)

Click **[OK]** to close the **Advanced Site Settings** dialog. It returns back to the **Login** dialog. Here you just click the **[Save]** button.

![images/wincsp-config.jpg](images/winscp-save.jpg)

Ok, ready? Now click the **[Login]** button to start your session. The result is shown on the next picture:

![images/wincsp-config.jpg](images/winscp-browser.jpg)

This tool works similar to the **Windows Explorer**. Some features that I like to mention:
- At the left tree you see your folder structure.
- Folder may have nested sub-folders.
- Folders also have files, which are listed on the big center panel.
- The center panel is divided in columns, describing each file:
  - Name column shows file names. Those greyed out are considered **hidden files** and should be considered as *part of the system*.
  - The second columns displays the **file size**.
  - The third column lists the **last time** the file was **changed**.
  - *Rights* shows the **UNIX file permissions**, which we will not cover here. There are tons of information about this stuff.
  - The *Owner* and *Group* are also part of the **UNIX file permissions** concept. For our case consider files belonging to the **root** as very special ones, that could be brick your printer if not correctly setup. And **mks** are owned by the *pseudo-user* dedicated to manage the *klipper* environment. 
- System wide configurations are done on the **root** domain and 3D printing specific configurations belongs to the **mks** domain.
- **root** user owns the entire system and are allowed to edit/manage all other domains. This the reason why the **root** user is also known as **super-user**
- The **mks** user owns a directory and it's path is `/home/mks`.
  


# **Appendix:** Pageant - The Key Agent

Run the **pageant** utility.

This tool creates an icon on your toolbar which is a simple SSH key agent. Keys are stored during the windows session and automatically used every time it is required.

![pageant-toolbar.jpg](images/pageant-toolbar.jpg)

Double click the icon to open the **Pageant Key List**:

![pageant-list.jpg](images/pageant-list.jpg)


## Loading the Key

Let us add the key to our list. Click the **[Add Key]** button. 
This opens a file selection dialog. Navigate to the folder we've added our private key and select the file. If you added a password to the key it is asked now.

If everything is ok, now you have the selected key in the list:

![pageant-list2.jpg](images/pageant-list2.jpg)


# Exercise 1: Repeat Configuration for the `mks` Account

The feature covered in this article can also be used on the normal `mks` account.

You can use the same key for both accounts or create a fresh one. If you carefully look at the **PuTTYgen** tool, you have a **[Load]** button. There you can load your private key and have access to the contents to repeat the operation on the other account.

> *Use the `root` account only for system specific settings. Klipper requires a user account and files created by the root account are usually locked for normal users. Following this recommendation will save you headaches.*

