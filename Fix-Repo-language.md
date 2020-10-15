After putting my work into the repo, I noticed that because there was a `test.html` file, GitHub detected my project is written in 99% HTML, which certainly not.
Thanks to [this blog](https://hackernoon.com/how-to-change-repo-language-in-github-c3e07819c5bb), I found a way.
GitHub is using a linguist library to do all the language detect works. We can "tell" the tool by adding a .gitattributes file and specify it in the file.
Thanks, web!