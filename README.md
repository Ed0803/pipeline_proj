# pipeline_proj

### Description

Creating a git repo and setting up pipeline to see docker environment and how image can be turned into containers and seeing how this can be shown on the webpage. Continually seeing CI/CD pipeline makeup too through 

### What has been done:

CD is being shown through dockerising for now
CI is still not being shown yet. 


## Progress throughout Task 

### Docker Image to Container
From: 
"
  docker run -d \
    --name pipeline-app \
    -p 8080:8080 \
    pipeline_proj:local
"

After the docker building from the image, it created a new localhost in the container as shown here:

![alt text](image.png)



### YAML Learning

The idea of YAML is that it is not a markup language which allows it to be readable for us humans

It gets parsed from a YAML parser and then fed into the pipeline machine allowing it to change different settings to run on command

this is where the CI and CD development comes in. 

in the ci-cd.yml file, we made sure to account for 

### Final Result 

got the hash code at the end for the repo! 

The delivery and depoyment worked with the pipeline -> YAML and DOCKER importance.

![alt text](image-1.png)

## USing Copilot Agentic AI

Downloaded the copilot into the git repo 

Used the pipeline-review to then consider using the instructions in skill.md 

Then it gave us results on the performance as shown below:

![alt text](image-2.png)
![alt text](image-3.png)


## Git Branching Strategies

There are 3 main branching strategies 

1. Git Simple Branching
  This is pretty much using a main branch and multiple feature branches to develop certain parts of the project and it would get merged later on. Very simple logic but developers have be very precise with the level of developing code and testing.
2. Git Flow Branching
  This is using the Devlelopment branch and then branching off to feature branches. There is also a release/* branch to be merged into production later and a Hotfix/* branch to fix emergencies too. This provides great structure and people can seperate development from production creating a safer environment for releasing new functionality. Bad part is the more complicated branch management and more potential for merge conflicts. 
3. Trunk Branching 
  The main becomes the trunk. We have shortlived branches for each of the features. We use Feature Flags too which would be commented out to hide functionality for the customers. This allows for fewer merge conflicts and faster feedbacks on the code as we review shorter changes of code and has higher CI/CD as code is being implemented everytime in short lived branches with not much accumulation