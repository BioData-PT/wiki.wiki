
## What do we use?

From now on, we will use a password management system called [Bitwarden](https://bitwarden.com) (or Vaultwarden), feel free to browse their website to know more about the product and, if you need any help, please read up on the documentation available on their Help Center. There, you’ll find many resources to help you use and familiarise yourself with the product.

## How to use it?

You can go to https://bitwarden.biodata.pt and manage your password vault in your browser. However, Bitwarden is more useful when installed as a browser extension or a smartphone app. You can find information on using Bitwarden on your devices [on the "Using in your browser and devices" section](#using-in-your-browser-and-devices).

## Creating an account and logging in

You should have received an email prompting you to join an organisation, following the link in that email will allow you to create an account. In the account creation process you will be prompted to choose a “Master Password”.

## The Master Password

The Master Password is a very special password in the sense that it allows access to all other passwords you’ve been assigned, or added on your own. As such it is very important that you keep it safe and private, as it allows access to all other passwords. Bitwarden can help you create secure, unique passwords for all your other accounts but the Master Password should be one a safe one that you memorise. You can write it down (preferably on a piece of paper, not electronically) and keep it somewhere safe to help you memorise it, as long as you don’t leave it somewhere where others have access to it.

> [!IMPORTANT]
> **Your master password:**
> * It is not transmissible, i.e. it is just yours
> * Should be long and hard to guess, but easy for you to memorise
> * Cannot be recovered

> [!NOTE]
> **Need help coming up with a strong password?**
>
> Watch [this video](https://youtu.be/TvrFpAFitQ0)


## About password recoverability
Please bear in mind that your Master Password cannot be recovered. There is no such thing as a “Forgot my Password” button because that will mostly defeat the purpose of a Password Manager. This software stores the passwords on the server in an encrypted form with the decryption key being derived from your Master Password (picture that all your passwords are stored in a physical safe and you’re the only one holding the key). If you loose your Master Password, your passwords are all gone and can’t be recovered. This is to assure that even if our password database is compromised, attackers can’t recover the passwords in it. For shared passwords in organizations, they are safe from people forgetting passwords as long as one of its members has access to them.

## BioData.pt Organisation
Shared passwords are stored in an “Organisation”, which you can access by pressing “Organizations” on the top bar. They are organized into collections, for which different permissions can be set as to allow different people to access/alter passwords. When creating a new password you can choose which organisation and which collection should it be inserted into.

[Please read the documentation on organisations to help you to learn more about this topic.](https://bitwarden.com/help/about-organizations/)

## Using in your browser and devices

Bitwarden works in most Browsers (e.g. Chrome, Firefox, Safari...) and Devices (Windows, macOS, iOS, Android...) and is able to keep an encrypted offline copy of your passwords and autofill login forms with your credentials. Start by going to the [Downloads page](https://bitwarden.com/download) and downloading the app for your device.

## Configuring the Bitwarden app to work with BioData.pt Bitwarden

By default, Bitwarden defaults to their commercial instance, that's not what you want, you want to connect to our instance. For that, you'll want to find the "Logging in using:" option under the Email address field, click on it, and select "Self-hosted"

![CleanShot 2023-11-02 at 14 43 34](https://github.com/BioData-PT/wiki/assets/1360438/a09b7c80-cb3d-4a8a-ab72-cf7478dd038d)

After that, a new modal will pop up, and you'll want to fill in the "Server URL" field with the address for the BioData.pt Bitwarden server: `https://bitwarden.biodata.pt`.

![CleanShot 2023-11-02 at 14 45 53](https://github.com/BioData-PT/wiki/assets/1360438/4c07651a-98bd-4632-95db-13ecfc07f570)

This is the only field you'll need to fill, if you see any other text fields, leave them blank. You can then press the 💾 button.

After that, you may fill in the Email Address and Master Password form fields with your credentials and proceed to log in.

## Autofill on PC

If you're using the PC browser extension, every time you navigate to a website that Bitwarden has credentials stored for, a number will appear under the Bitwarden icon, corresponding to the number of different credentials for that website the app has stored in its Vault.

![CleanShot 2023-11-02 at 14 52 25](https://github.com/BioData-PT/wiki/assets/1360438/52e5be7e-0f95-46d9-abdb-6b49f5da818e)

If you click on it, you can select the credentials you want to log in with, alternatively you can use the keyboard shortcut
<kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd> on macOS, or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd> on Windows to autofill the login form. If you have multiple credentials available, pressing the shortcut again will cycle through the credentials available.