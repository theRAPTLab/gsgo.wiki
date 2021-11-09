When connecting SourceTree with GitLab, you need to use the **Add Account** section under Preferences.

1.	On GitLab Account, create a **Personal Access Token** and save it in your password manager. This is an "application password" used in place of your own account password.

2.	In SourceTree Preferences, create an account for GitLab.com and let it **generate a key**. Provide a **passphrase** for the key pair, and save the passphrase in your password manager.

3.	Confirm access via SourceTree works, then add the generated `git-Gitlab` keyfile pair to this secure note.

4.	On Mac, add the key to the keychain (this is a special option on MacOS to use the built-in keychain): 
```
ssh-add -K ~/.ssh/git-GitLab.
```
(you may have to `chmod 600` the key file before SSH will use it)

5.	Edit `~/.ssh/config` if necessary (SourceTree should have added it)...in some cases it may **mess up** and put an incorrect HostName in (GitLab instead of gitlab.com)

```
Host *
  UseKeychain yes
  AddKeysToAgent yes
  IdentityFile ~/.ssh/git-GitLab
```
