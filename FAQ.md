# Frequently Asked Questions

A list of frequently asked questions related to common issues:

 1. [How to open a new issue](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/FAQ#how-to-open-a-new-issue)
 2. [Outdated configuration files](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/FAQ#outdated-configuration-files)
 2. [Incorrect character rendering](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/FAQ#incorrect-character-rendering)
 4. [Support for systems other than the MS Windows family](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/FAQ#support-for-systems-other-than-the-ms-windows-family)

## How to open a new issue

Before you open a new issue to report a bug, try to follow the rules below:
1. Make sure that the problem is also reproducible in the [latest release of the program](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/Testing#using-the-latest-release-portable-version-of-notepad). If you'd like, you can also test the [current build version](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/Testing#using-the-current-build-version-of-notepad). If the problem is not strictly related to the Notepad ++ installation process (and in the installation version in general) then testing the problem in the portable version is the best solution ([instruction](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/Testing)).
2. Check if the problem you describe has not already been opened. You can do this by searching this repository for words similar to your. In the upper left corner of this page, enter your phrase and click the `In this repository` button. After the search check the results for the `Issues` tab (both `Open` and `Closed`). If there is no similar issue, you can open a new one, otherwise you can add your comments to the existing issue. 
3. When you open a new issue you will receive an initial template to fill out. Try to follow it, in particular, never skip `Debug Information` section. 
4. For issue related to text or code put it in a form that can be copied (use delimiters [\`\`\` Your code here \`\`\`](https://docs.github.com/en/github/writing-on-github/creating-and-highlighting-code-blocks) or [attach a file](https://docs.github.com/en/github/writing-on-github/working-with-advanced-formatting/attaching-files)). The print screen should only be an addition, not a source for reproducing your problem!

##  Outdated configuration files

Some problems may arise because of outdated configuration files. The easiest way to determine this case is repeat the problem in the latest portable version ([instruction](https://github.com/notepad-plus-plus/notepad-plus-plus/wiki/Testing)). If everything works fine in the portable version, you should locate your configuration files and update them manually. Depending on the situation different `.xml` files should be update (check the manual for [configuration files details](https://npp-user-manual.org/docs/config-files/)).

References: [#9806](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/9806)

##  Incorrect character rendering

If you have a problem with incorrect character rendering then you can try`DirectWrite` option as follow:
```
Settings > Preferences... > MISC. >  Use DirectWrite (May improve rendering special characters, need to restart Notepad++)
```

Keep in mind that enabling this option may cause some [performance issues](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/8698).

References: [#9805](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/9805), [#9747](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/9747), [#2287](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/2287), [#3747](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/3747), [#8702](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/8702), [#8613](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/8613)

## Support for systems other than the MS Windows family ##

Notepad ++ is created only for systems from the MS Windows family ([list of currently supported OS versions](https://github.com/notepad-plus-plus/notepad-plus-plus/blob/master/SUPPORTED_SYSTEM.md)). Due to lack of human resources, there are no plans to porting Notepad++ to other systems. If necessary, you can try use some Windows API emulator (e.g. Wine under Linux or [similar solutions for Mac OS](https://community.notepad-plus-plus.org/topic/18948/notepad-for-mac)). You can also use some virtual machines software. 

Keep in mind that the above solutions introduce an additional layer, which may reduce program performance, also not everything may work properly.

References: [9816](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/9816), [7548](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/7548), [6151](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/6151), [5162](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/5162), [332](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/332),  [108](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/108).