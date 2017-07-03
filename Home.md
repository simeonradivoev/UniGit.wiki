UniGit is an extension for [Unity3d](https://unity3d.com/) that allows developers to quickly utilize the features of [Git](https://git-scm.com/) VCS right inside the Editor itself.<br>
UniGit utilizes the [libgit2sharp](https://github.com/libgit2/libgit2sharp) library.

# Features
Some of the features include things like:
* A Commit History with change inspection
* File Difference inspector
* Project View overlays, with status icons
* Remote, Branch and Git settings
* Merging, Pulling and Fetching
* Blaming
* Stashing
* Branches
* A Security manager
* File conflict resolvement
* Support for External programs like TortoiseGit
* Support for Credential Managers like Windows Credentials Manager
* (Beta) Support for Git LFS

To see a more comprehensive list of all the features and their descriptions check the [Features Page](https://github.com/simeonradivoev/UniGit/wiki/Features)

# Limitations
Some of the limitations of UniGit come mainly from libgit2sharp itself.
* Pushing and Fetching only work with HTTP or HTTPS (libgit2sharp limitation)
* Inbuilt Security Manager only works on windows (for now)

# Screenshots
### History Window
![Git history window](https://github.com/simeonradivoev/UniGit/raw/master/Assets/Editor%20Default%20Resources/UniGit/Textures/HistoryScreenshot.png)
### Diff Window
![Git Diff Window](https://github.com/simeonradivoev/UniGit/raw/master/Assets/Editor%20Default%20Resources/UniGit/Textures/DiffScreenshot.png)
### Project View status overlays
![Project View Overlays](https://github.com/simeonradivoev/UniGit/raw/master/Assets/Editor%20Default%20Resources/UniGit/Textures/ProjectScreenshot.png)
### Settings window
![Settings window](https://github.com/simeonradivoev/UniGit/raw/master/Assets/Editor%20Default%20Resources/UniGit/Textures/SettingsGeneralScreenshot.png)
### Blame Window
![Blame Window](https://github.com/simeonradivoev/UniGit/raw/master/Assets/Editor%20Default%20Resources/UniGit/Textures/GitBlame.png)