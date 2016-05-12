0. Fork your own code base
 
  Click "Fork" button on the top right of the project page

1. Setup ENV

 `# git clone https://github.com/YOUR_ACCOUNT/nvme.git`

 `# git remote add official https://github.com/vmware/nvme.git`

2. Develop a feature

 `# git fetch official develop`

 `# git checkout -b feature/feature-a official/develop`

 `# git add`

 `# git commit`

 `# git add`

 `# git commit`

3. Rebase and push to Github

 `# git checkout feature/feature-a`

 `# git fetch official develop`

 `# git rebase -i official/develop`

  …

 `# git push origin +feature/feature-a (-- force)`

4. Now create pull request on Github.