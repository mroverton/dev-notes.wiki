# brew
```
brew upgrade
brew cask upgrade
brew info --installed <item>
brew list | while read cask; do echo -n "$cask -> "; brew deps $cask | awk '{printf(" %s ", $0)}'; echo ""; done
```
