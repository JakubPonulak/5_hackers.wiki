To understand how our repository works, and how you can contribute, "5 Hackers" has created this page. Along with definitions and explanations for GitHub-related topics, this page includes guidelines and rules about using or contributing to our code.

**How did we start this project?**

One of our team members rebased their project from last trimester, and pushed it to a new repository. The other members of the team cloned that repository and made the correct adjustments so that they can commit and push to it.

**How did we manage commits and avoid problems?**

Whenever small changes are made, we use normal commits and pushes, making sure that every commit is well explained, so that any small errors can quickly be identified and corrected by other members. When contributors work on something bigger, they create branches in our program to preserve its integrity while being able to create and test new code. Once they finish, they can make a pull request, which will be reviewed by other team members to make sure it works well and doesn't cause any problems.

**Have we considered branching techniques with pull requests?**

While we haven't made any additions or modifications that would benefit from branching, we are aware that this is a viable option, and might use these functions in the future.

**What actions will you  take this Trimester to get better at managing merge or commit  problems?**

This trimester we will make sure to include more details in our commit descriptions. Commits should include an explanation of what additions / modifications were made, what files were edited, and possible problems or errors (e.g. "Doesn't work with prime numbers" or "Turns off after 5 minutes of no usage")

## Terminology

**Pull Requests**: A process used to merge code from forks or branches onto the main branch of a project. Similar to normal pulls, but allow owners or admins to review and check the request before pulling it to the main branch of a project.

**Branches**: Projects consist of a "main" branch, from which other branches can be made. These are separate from the main branch, and allow for code to be worked on and tested without affecting the main program / project, keeping it more stable. Branches are eventually merged into "main" after work is completed using a pull request.

**Forks**: Similar to branches, but creates a new repository instead of making a small addition to the original project. Can also be merged with pull requests, but is generally used to start new projects using the basis of old ones. This is how we created this repository.


## Branch Creation / Application

To create a branch, navigate to the Git dropdown in Intellij. Select "New branch", and give it a name that describes it well. Now you can work on this branch without affecting the main one. Once you finish working on your branch, commit and push like you normally would, then navigate to "Pull requests" in a GitHub repository, and select the branch you have been working on. Include a description of what you have added or modified, and click on "Create pull request". Now, the owner of the original repository needs to review and accept your request before it can be merged into their project. To switch back to the main branch, select "Branches" in the Git dropdown, click on main, and select "checkout".


## Policy

- No project / repository should have a ".idea" folder. The folder should be included in ".gitignore" along with other files that users don't want commited and pushed to a repository
- Commits should regularly be made while coding, and should consist of changes only in relevant files. For example, someone working on their "About Me" page should commit significant changes/additions to that page, and should commit before making changes in other unrelated files. 
- When pushing code to GitHub, make sure to include what you did in the description, as this not only helps with documentation but also helps us find mistakes or errors faster. Descriptions should include the names of the files that you edited, a description of what you added or what you changed, and any other important information, such as "requires a VPN" or "prone to crash with odd numbers"
- When creating or modifying code, make sure to plan ahead on how you will push your work. If your changes are small and modify one or two files, you can simply commit and push once you're sure the project runs correctly. If you plan on creating a new program, or something else that requires a lot of time and testing, create a new branch on work on that instead. Once you finish, you can create a pull request for your work to be merged

