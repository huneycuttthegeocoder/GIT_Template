## GIT Workflow 
* #### Creating a GIT Repository
    1.	Create GIT Repository in remote
    

    2.	Create Local Folder Structure

        ```text
            📁<ProjectName>/
                📁Development/
                📁Production/
        ```

    3.	Clone remote Repo or Push Existing Repo
        * If pushing an existing Repo, have the Repo in the Development folder


            

        


* ####	Working with Repo
    * ##### Setting up PROD Branch
    4.	In terminal (CMD or Powershell, I prefer powershell) navigate to your GIT Repo
        ```powershell
            CD <some GIT Repo Local location>
        ```
    5.	Rename “main” or “master” branch to “Prod”
        https://stackoverflow.com/a/6591218/8721625

        1. Rename “main” or “master” to "PROD"
        ```
            git branch -m <master/main> PROD
        ```
        2. Push to Remote (origin) and delete "main" or "master" in Remote
        ```
            git push origin -u PROD
            git push origin --delete <master/main>
        ```

    * ##### Working with Branchs
        PROD will be the Production Branch. 
        A Production Repo should always be in the Prodcution Folder. 
        All updates should be done in a clone of the Production Repo, in a branch with the Version name. 

        I created the following script to make cloning a prod and getting all branches into a new development folder easy.
        [Clone a REPO from URL and all its branches into new Folder with Custom Name, Option to get all branches and remove remote](Scripts/gitCloneBranches.ps1)

        The folder hierarchy is as followed: 

        ```
            📁<ProjectName>/
                📁Development/
                    <Version_1_0> GIT REPO, Clone of PROD that has a branched named Version_1_0. 
                📁Production/
                    <Project Name> GIT REPO with PROD as the checked out branch
        ```

        Prodcution REPO should be as followed.
        ```
            📁<ProjectName>/
                📁Production/
                    <Project Name> GIT REPO with PROD as the checked out branch
                        🔴PROD - ALWAYS CHECKED OUT
                            ↘
                            🟡 Version_1_0
                            ↘                           
                            🟡 Version_2_0

        ```
        Development REPOs should be as followed:

        ```
            📁<ProjectName>/
                📁Development/
                    <Version Number> Clone of PROD that has a branched as Version Number. 
                        🔴PROD
                            ↘
                            🟡 Version_1_0
                                ↘
                                🟡 Version_1_0_Testing

                    <Version Number> Clone of PROD that has a branched as Version Number. 
                        🔴PROD
                            ↘
                            🟡 Version_1_0
                            ↘
                            🟡 Version_2_0
                                ↘
                                🟡 Version_2_0_Testing
        ```

    * ##### TESTING
        Testing should be done in the testing version. 

    * ##### Moving a version to PROD
        **TO BE DONE IN THE VERSION REPO**
        ```
            📁<ProjectName>/
                📁Development/
                    <Version Number> Clone of PROD that has a branched as Version Number. 
                        🔴PROD
                            ↘
                            🟡 Version_1_0
        ```
    1. Commit and push all changes in the version branch.
        ```
            git checkout <Version Number>
            git commit -am "Message for my commit"  #stage and commit in one line
            git push origin --all
        ```
    2. Checkout PROD Branch and Merge changes in Version Branch
    
        ```
            git checkout PROD
            git merge <Version Number>
            git push origin --all
        ```
    * ##### Updating PROD Repo
        **TO BE DONE IN THE PRODUCTION REPO**
        ```
            📁<ProjectName>/
                📁Production/
                    <Project Name> GIT REPO with PROD as the checked out branch
                        🔴PROD - ALWAYS CHECKED OUT
        ```

    1. Get new Version branch from remote
        ```
            git fetch origin <Version Number>:<Version Number>
        ```
    2. Update PROD Branch
        ```
            git checkout PROD
            git pull --all   
        ```
