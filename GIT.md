# GIT Notes
# ~/.gitconfig

## aliases
```
[alias]
    a = add
    ac = commit -am
    b = branch
    ba = branch -a
    c = commit -m
    cf = config --global -e
    cfl = config --local -e
    config-edit = config --global -e
    co = checkout
    cp = cherry-pick
    ci = commit
    d = diff
    dn = diff --name-only
    f = fetch
    fa = fetch --all -p
    i = pull
    in = log ..@{u} --oneline
    ir = pull -r
    l = log --graph --pretty=format:'%C(cyan)%h%C(reset) -%C(yellow)%d%C(reset) %s %C(green)(%cr) %C(bold blue)<%an>%C(reset)' --abbrev-commit
    ll = log --graph --abbrev-commit --decorate --date=format:\"%Y-%m-%d %H:%M:%S\" --format=format:\"%ad %C(bold cyan)%h %s%C(dim white) - %an%C(reset) %C(bold green)(%ar)%C(reset)%C(bold yellow)%d%C(reset)\"
    la = log --graph --abbrev-commit --decorate --all --tags --format=format:\"%C(bold blue)%h%C(reset) - %C(bold cyan)%h %s%C(dim white) - %an%C(reset) %C(bold green)(%ar)%C(reset)%C(bold yellow)%d%C(reset)%n %C(white)%s%C(reset)\"
    ln = log --name-status --oneline
    lt = log --format=\"%h (%an)%d - %s\" --decorate --graph
    lo = log --format=\"%h %s (%an) %ci %d\" --graph
    ls = ls-files
    ls0 = ls-files -z
    lsi = ls-files --others -i --exclude-standard
    lsu = ls-files -o --exclude-standard
    modified-files = ls-files -m
    m = merge
    mt = mergetool
    new = !gitk --all --not ORIG_HEAD
    o = push
    out = log @{u}.. --oneline
    r = reset HEAD
    ri = rebase -i
    rr = remote -v
    s = status
    si = status --ignored
    ss = status -s -b
    timeline = log --graph --branches --pretty=oneline --decorate
    mkbranch = "!f(){ git branch ${1} && git co ${1} && git push origin ${1} && git branch --set-upstream-to=remotes/origin/${1} ; };f"
    rmbranch = "!f(){ git branch -d ${1} ; git push origin --delete ${1}; };f"
```
