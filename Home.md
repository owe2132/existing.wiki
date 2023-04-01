Welcome to the existing wiki!
…or create a new repository on the command line
echo "# existing" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/owe2132/existing.git
git push -u origin main