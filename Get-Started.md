Hey if you landed here; you most likely encountered a bug with Automatic Configurator(main component of quick start) / it is not supported for your OS. This means you'll unfortunately have to spend 3-5 minutes on configuring Fansly Scraper manually. This process is only required to be done once, at the first boot up of fansly scraper! So don't worry!

[Click me if you want to know why this is required!](https://github.com/Avnsx/fansly/wiki/Explanation-of-provided-programs-&-their-functionality#1-fansly-scraper)

# Manual Way
1. Make sure you have registered an account on fansly and are currently logged into it with your webbrowser.
2. Go to whatever creators account page and open your browsers [developer console](https://developer.chrome.com/docs/devtools/open/) (Most often Key: F12)
3. Click on the "Network" tab in your developer console and reload the website by using the rotating arrow symbol to the left of your browsers address bar(Key: F5), while having the developer console open. Now do the steps on the following picture:
4. [![Developer Tools Instruction](https://i.imgur.com/jzmZZyB.png)](https://camo.githubusercontent.com/116936537c4c1addf8410d9b0a67bedb27e814afc42f336be1ea085d422ab737/68747470733a2f2f692e696d6775722e636f6d2f6a7a6d5a5a79422e706e67)
5. Now paste both of the strings - that were on the right side of ``authorization:`` & ``User-Agent:`` - which you just copied, as shown in the picture above. Into the configuration file (config.ini) and replace the two strings with their corresponding values. (1. ``[MyAccount]`` > ``Authorization_Token=`` paste the value for ``authorization:``; 2. ``[MyAccount]`` > ``User_Agent=`` paste the value for ``User-Agent:``.
6. Replace the value for ``[TargetedCreator]`` > ``Username=`` with whatever content creator you wish.
7. Save the ``config.ini`` file(into the same directory as fansly scraper) with the changes you've done to it, close it & then start up fansly scraper.

***

After completing any of the configuration tutorials [Quick Start](https://github.com/Avnsx/fansly#-quick-start) / [Get Started](https://github.com/Avnsx/fansly/wiki/Get-Started); in the future you'll only need to change the creator name for Targeted Creator > Username in ``config.ini`` for every further use case on other creators.
