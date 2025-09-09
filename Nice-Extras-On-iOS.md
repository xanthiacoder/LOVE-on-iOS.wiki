# Nice Extras On iOS
## Helpful Free Apps To Download
### Working Copy
* To use git features on your iOS device
* Download from the App Store https://apps.apple.com/sg/app/working-copy-git-client/id896694807
* Setup Identities with Signing Key
* Login to GitHub (or where your repositories are)
* Clone a repository (I cloned [LOVE-on-iOS](https://github.com/xanthiacoder/LOVE-on-iOS))
* Read more at https://forum.obsidian.md/t/mobile-setting-up-ios-git-based-syncing-with-mobile-app-using-working-copy/16499
### iSH Shell
* To use git features and other linux command line tools on your iOS device
* Download from the App Store https://apps.apple.com/sg/app/ish-shell/id1436902243
* First time set up
> 1. Update Alpine repos: apk update
> 2. Install git: apk add git
> 3. Create a directory in your home directory: cd ~ && mkdir nameofdirectory
> 4. Mount your local folder into directory: Run mount -t ios . nameofdirectory
> 5. Clone your git repository: cd nameofdirectory
> 6. Clone your git reposirory: git clone <repo url link> . 
* To push changes
> 1. while in nameofdirectory: git status
> 2. First time Set username: git config user.name <yourname>
> 3. First time Set e-mail address: git config user.email "yourname@your.email.com"
> 3. You may need to use a Personal Access Token, [read more...](https://www.geeksforgeeks.org/git/how-to-fix-support-for-password-authentication-was-removed/)
> 4. Add all files into the commit: git add .
> 5. Commit: git commit -m "Commit comments"
> 6. Push: git push
* To pull changes
> 1. Bring remote refs up to date: git remote update
> 2. Check status: git status
> 3. Update from the remote repo: git pull
* Read more at https://forum.obsidian.md/t/mobile-sync-with-git-on-ios-for-free-using-ish/20861
