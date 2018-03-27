UniGit provides 2 options for security. One is the inbuilt credentials manager and the other is external credential managers. If there are not credentials or you just want to override with custom credentials on each push, pull or fetch you can do so in the Push, Pull and Fetch wizzards

Note that if no credentials are provided for the appropriate remote automatic fetching will not work.

# Security Settings

Each security credential will be used based on its url. When connecting to a remote with a given URL the appropriate credential will be used. 

Note that the URL is different from the name. The name is only for organisational purposes only and the URL is shown in the header of the credential entry as seen below.

# UniGit Credential Manager

![Intrnal Security Settings](https://github.com/simeonradivoev/UniGit/raw/master/Images/security_settings.png)

UniGit encrypts passwords using windows api and stores them locally for later use.

# External Credential Manager

![Intrnal Security Settings](https://github.com/simeonradivoev/UniGit/raw/master/Images/security_settings_external.png)

The manager URL is the url the credential will use when searching the external credentials manager for that url. That way there can be multiple remote credentials with a single manager URL, for example to a single site's url.

Removing an entry using an external manager will prompt you if you want to delete the credential in the external manager as well.

If an entry with the provided manager URL does not exist in the external manager a new one can be reating by filling in the `new username` and `new password` and hitting the `new external` button.

As of now the existing support for external managers is as follows:
* **Windows Credentials Manager** - Using the Windows built in Credentials Manager (Windows Only)

![Windows Credentials Manager](https://msegceporticoprodassets.blob.core.windows.net/inline-media/7a91c53e-f719-4762-830c-af9d7723de3a-en)