## Git workflow

### 1st scenario: preparing the first pull request

```
# clone QA catalogue at Github.com ... then

git clone https://github.com/YOUR_NAME/metadata-qa-marc.git metadata-qa-marc
cd metadata-qa-marc

# create a new branch locally for the pull request (the name should reflect the ticket ID and title)
git checkout -b 123-COOL-FEATURE

# working on the branch ... then commit changes
git commit -am "issue #123: explanation of changes"

# upload the new branch to https://github.com/YOUR_NAME/metadata-qa-marc
git push -u origin 123-COOL-FEATURE

# ... then create pull request at github.com/YOUR_NAME/metadata-qa-marc
```