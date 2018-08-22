# Pebbles-Meta
Primary purpose is to manage multi-tiered repositories within the Pebbles MSE. Contains files leveraged for CI/CD, centralized documentation, and other useful files needed in the Pebbles MSE.

## Gitting Meta
In your command prompt, navigate to where you plan to store the project, then run the following commands:
* **npm install meta**
* **git clone https://github.com/revabam/pebbles-meta.git**
* **cd pebbles-meta**
* **meta git pull**

## Using Meta with Git
Meta is used to run git commands on all of the nested repositories in the meta repository.
### Common Commands
* **meta git checkout -b _branch-name_** - Changes all of the nested repositories to use the specified branch.<br>
* **meta git pull** - Causes all of the nested repositories to pull from which ever branch they each currently have checked out.
* **meta git push origin _branch-name_** - Pushes all commits in the nested repositories to the specified branch on each repository.


_meta works with all the git commands, it just executes on all of the repositories at once._