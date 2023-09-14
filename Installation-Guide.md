> ⚠️ **Warning:** Synectic requires that a Git client (version 2.5+) be installed and available in order to natively execute git commands such as `git checkout`. Please verify that you have a Git client installed on your system before proceeding with the installation.

Synectic can be installed from pre-built releases for:

<details>
<summary><img src="https://github.com/FortAwesome/Font-Awesome/blob/6.x/svgs/brands/apple.svg" width="16" height="16"> MacOS</summary>

1. Download the <code>dmg</code> release from: [https://nomatic.dev/synectic](https://nomatic.dev/synectic)

2. Locate and open the <code>dmg</code> file. 
<img src="https://github.com/EPICLab/synectic/assets/6432572/ee6df62d-6d58-46e3-889c-115a5a97b2f6" width="600" />

3. Drag the <code>synectic</code> application into the _Applications_ folder of your system.
<img src="https://github.com/EPICLab/synectic/assets/6432572/c8cf9d6a-f558-4967-9f7a-3aac58d61cd2" width="600" />

4. Launch the newly installed Synectic application. For instructions on different methods of launching applications in MacOS, see [_Open apps on Mac_](https://support.apple.com/guide/mac-help/open-apps-mchlp1014/mac).

⚠️ **Warning:** By default, MacOS protects users from malware by preventing software from being installed from unknown sources. This generally restricts any software not installed from the `Mac App Store` or `identified developers`. This second category refers to software produced by developers using an [Apple Developer ID certificate](https://developer.apple.com/support/certificates/), and requires purchasing an Apple Developer Program membership. Since this is experimental research software, we are not currently able to purchase certificates and sign MacOS builds for Synectic.

Therefore, the following error message is likely to appear when first launching Synectic:

<img src="https://github.com/EPICLab/synectic/assets/6432572/eb869357-fcba-4c4c-930c-f5a4e4298836" width="375" />

```term
"synectic" cannot be opened because the developer cannot be verified
```

To resolve this issue, you will need to do the following:

* Open `Finder` and navigate to the `Applications` folder

* Locate the `synectic` application
    
![Screen Shot 2022-02-16 at 11 52 32 AM](https://user-images.githubusercontent.com/6432572/154344911-34fc48c1-2a48-4377-8ec5-d1302a675fe4.png)

* Right-click on the `synectic` application and select `Open`
    
![Screen Shot 2022-02-16 at 11 55 02 AM](https://user-images.githubusercontent.com/6432572/154345297-0439363a-0453-4b15-9b9e-df9f3ed71e78.png)

* Select `Open` from the dialog that appears indicating `macOS cannot verify the developer of "synectic". Are you sure you want to open it?`
    
![Screen Shot 2022-02-16 at 11 52 43 AM](https://user-images.githubusercontent.com/6432572/154344998-ee984e2e-a95c-483e-b9a8-bdd87442d08f.png) 

* Synectic should now launch, and all subsequent launches should work without any additional warnings.
</details>

<details>
<summary><img src="https://github.com/FortAwesome/Font-Awesome/blob/6.x/svgs/brands/linux.svg" width="16" height="16"> Linux</summary>

1. Downloads the <code>deb</code> (Debian-based, e.g. Ubuntu) or <code>rpm</code> (RedHat-based, e.g. Fedora) release from: [https://nomatic.dev/synectic](https://nomatic.dev/synectic)

2. Install the <code>deb</code> or <code>rpm</code> package using your distributions preferred method for installing new applications.
<img src="https://github.com/EPICLab/synectic/assets/6432572/680e3293-c70b-4cb4-a475-f90bc12acef4" width="600" />

⚠️ **Warning:** Some Linux distributions default to opening <code>deb</code> or <code>rpm</code> files with compressed archive tools, such as [File Roller](https://wiki.gnome.org/Apps/FileRoller) on GNOME-based desktops. To get around this issue, follow your Linux distributions documentation for installing these types of application files. As an example, on Ubuntu Linux you can right-click on the <code>deb</code> file and select <code>Open with Other Application</code> in order to switch from opening using the <i>Archive Manager</i> to opening using the <i>Software Install</i> application.

<img src="https://github.com/EPICLab/synectic/assets/6432572/9abd7c32-28fe-4313-9f99-206b07256c4e" width="600" />

3. Launch the newly installed Synectic application.

</details>

<details>
<summary><img src="https://github.com/FortAwesome/Font-Awesome/blob/6.x/svgs/brands/windows.svg" width="16" height="16"> Windows</summary>

1. Download the <code>exe</code> or <code>nupkg</code> (<a href="https://www.electronforge.io/config/makers/squirrel.windows">Squirrel.Windows</a> target) release from: [https://nomatic.dev/synectic](https://nomatic.dev/synectic)

<img src="https://github.com/EPICLab/synectic/assets/6432572/52731922-edd1-4f29-b551-38746f22a64a" width="800" />

2. For installing the <code>nupkg</code> package, refer to [NuGet documentation](https://learn.microsoft.com/en-us/nuget/).

3. Launch the Synectic application by double-clicking on the <code>exe</code> file, or launching the application through the NuGet package manager (if using the <code>nupkg</code> package).

⚠️ **Warning:** Windows 10 and 11 include two technologies for [Application Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/windows-defender-application-control/wdac): **Windows Defender Application Control (WDAC)** and **AppLocker**. By default, these technologies restrict applications that were not signed with a valid [Authenticode](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode) key from executing. Since this is experimental research software, we are not currently able to purchase certificates and sign Windows installers for Synectic.

⚠️ **Warning:** Running Git 2.35.2 and higher with Synectic on Windows can result in <a href="https://github.com/EPICLab/synectic/issues/1275"><code>fatal: detected dubious ownership in repository</code></a> errors due to [stricter repository ownership checks](https://github.blog/2022-04-18-highlights-from-git-2-36/#stricter-repository-ownership-checks). This security feature of Git can be bypassed by running `git config --global safe.directory '*'` once on your Windows system, but be aware that doing so will disable this security feature globally on your system.

</details>

<details>
<summary><img src="https://github.com/FortAwesome/Font-Awesome/blob/6.x/svgs/solid/code.svg" width="16" height="16"> Source code</summary>

> <img src="https://github.com/FortAwesome/Font-Awesome/blob/6.x/svgs/solid/circle-info.svg" width="16" /> Instructions for compiling and bundling from source are available in the [README](https://github.com/EPICLab/synectic#install)

1. Downloads the <code>zip</code> or <code>tar.gz</code> files for the latest release from: [EPICLab/synectic](https://github.com/EPICLab/synectic/releases), or alternatively clone this repository:
   ```bash
   git clone git@github.com:EPICLab/synectic.git
   ```
2. Install [Node.js](https://nodejs.org/en/).
3. Install [Yarn](https://yarnpkg.com/lang/en/) Package Manager.
4. Move into the project root directory:
   ```bash
   cd synectic
   ```
5. Install project dependencies (`npm`/`npx` can also be used, but `yarn` is preferred):
   ```bash
   yarn install
   ```
6. Build and run Synectic IDE:
   ```bash
   yarn start
   ```
</details>