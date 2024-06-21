Welcome to the 21CSR208-KEC wiki!

Started with the linux commands and the Operating sysytems and its working in the devops.

Linux commands: 

   Basic commands:
     pwd, cd, ls

   Directory/File Commands:
     mkdir, rmdir, touch, rm, cp, mv
     


![linux commands implementation](https://github.com/SriRam-3/21CSR208---kec/assets/119404447/483e588d-cc18-4931-8b56-1bbabdb6390f)

SDLC:

Software development life cycle has certain process which are followed and there are models to proceed with the SDLC.

Models like Waterfall,Spiral,Agile,Devops,etc.,

What is devops?

It is where different tools are used to reduce the overall time of the production by automating different process through CI/CD. 

![download](https://github.com/SriRam-3/21CSR208---kec/assets/119404447/dd7a5b0f-6a50-4aff-9071-0c2501fe5f16)

Devops follow certain procedure as follows:

Source Code Management(Version Control)

CI - Continious Integration 

Build Stage

Automated Testing

Continious Deployment/Delivery

Configuration Management

Monitoring and Loging

Release Management

Feedback loop

Git & Github:

commands:

git init,git add <filename>,git commit -m "msg",git checkout -b branchname,

git log,git status,git remote add origin "url",git push origin <branchname>

steps to proceed for commit and push:

1 - create new folder -> open in terminal -> git init

2 - ".git" folder is created 

3 - create a new file and add contents

4 - git add filename -> moves to staging area

5 - git commit -m msg -> commits the change in the branch

6 - git branch -M main -> git remote add origin ->git push origin branchname


steps to procced for pull request:

1 - create a new branch -> add content to the file -> git add filename -> git commit -m msg -> git push origin branchname

2 - In github go to pull request tab -> new pull request -> choose the base branch and compare branch

3 - click pull request 

4 - if the merge is blocked because of review, once the collaborator approves the change the merging can be done

Steps to procced for pipeline CI:

1 - Go to github actions tab

2 - start a simple workflow

3 - create the yaml file and commit changes

4 - Go to github actions tab and see the workflow is working or not.