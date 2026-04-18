# yarova-ca-github-profile

How GitHub displays the organization profile page at [github.com/yarova-ca](https://github.com/yarova-ca).

## Deploy

Create a repository in the yarova-ca organization named `.github`:

```bash
gh repo create yarova-ca/.github --public --description "Organization profile"
git clone git@github.com:yarova-ca/.github.git
cp -r profile .github-repo/profile
cd .github-repo
git add profile/README.md
git commit -m "profile README"
git push origin main
```

The content of `profile/README.md` will automatically appear at `github.com/yarova-ca` for all visitors.

## Content source

See `profile/README.md` in this folder. Edit there, push, done.
