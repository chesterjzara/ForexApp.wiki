Welcome to the ForexApp wiki!

# Setup Instructions

## PC Setup
* Assuming we have Eclipse installed
* Download SQLite Studio for ease of checking/testing DB - https://sqlitestudio.pl/

## Setup Git In Eclipse:
* To authenticate in Eclipse you need a token from your github account, not your usual password
    * Create one here - https://github.com/settings/tokens - use the Classic token option
        * Make sure to include Repo access or you can't push to the repo - I just added all access points
        * ![image](https://github.com/chesterjzara/ForexApp/assets/6488513/c6bf8123-339a-4388-b096-cbe47bd3168d)

## Clone this repo to an Eclipse Project
* https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-to-import-a-Maven-project-from-GitHub-into-Eclipse
    * ![image](https://github.com/chesterjzara/ForexApp/assets/6488513/9d0b082e-084f-4e70-a0c1-1372e07b5f7b)
    * Import –> Projects from Git (with smart import)
    * ![image](https://github.com/chesterjzara/ForexApp/assets/6488513/67354ad8-3847-43f3-8c62-d00253326b13)
    * ![image](https://github.com/chesterjzara/ForexApp/assets/6488513/f2524c49-eb6d-4344-a0f0-765e9da40d24)
        * Paste in the URI copied from the repo
        * Use your github logins as the user
        * Use the token create above as your password
* Afterwards, the build path should look like this based on the Maven pom file:
    * ![image](https://github.com/chesterjzara/ForexApp/assets/6488513/eb656ca2-9f71-4f31-801d-b491464f01ee)


## Maven Setup (Maybe) Needed:
* [The trick to add maven dependency||Enable index downloads in Eclipse for Maven dependency search?](https://www.youtube.com/watch?v=yHuMJffPxgM)
* Then in Maven Repositories right-click > Rebuild Index

### Add Maven dependency
* https://stackoverflow.com/questions/9164893/how-do-i-add-a-maven-dependency-in-eclipse
* https://www.youtube.com/watch?v=yHuMJffPxgM

# Random info for my initial setup.... may or may not be useful later
* Push to Github - [How to push Eclipse Project to GitHub | Share Eclipse Project to GitHub](https://www.youtube.com/watch?v=B2N1AKIQfnY)


