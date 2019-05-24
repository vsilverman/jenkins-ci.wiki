Welcome to the Jenkins Continuous Integration Overview!

Purpose of this overview is to show how to automate the process of building, testing and deploying 
your java and python apps using Jenkins Pipeline.

To start the process follow [these instructions](https://github.com/vsilverman/jenkins-ci)

After starting Jenkins and properly configuring your account according to above instructions 
you may point your browser to https://localhost:8080 and login to your Jenkins account as 
admin user with demo/demo (login_name/password) credentials.

![Jenkins Demo Login](https://user-images.githubusercontent.com/2159948/58136193-1d8b3b00-7be2-11e9-8370-827acc434747.png)

Verify that you can successfully sign-in.

![Jenkins All](https://raw.githubusercontent.com/art-101/images/master/JenkinsAll.png)

LOOK AT ACTIVITY inside Jenkins-BlueOcean

![Jenkins-BlueOcean-activity](https://user-images.githubusercontent.com/2159948/58137919-0c91f800-7be9-11e9-861e-6f7683fa01c4.png)

Now run new builds and after that restart any previously executed job. 

![Jenkins-BlueOcean-BuildJavaApp](https://raw.githubusercontent.com/art-101/images/master/JenkinsBlueOceanBuildJavaApp.png)

Watch execution of your pipeline and observe how after build steps the test steps will follow

![](https://raw.githubusercontent.com/art-101/images/master/JenkinsBlueOceanPipeline-57.png)

Wait until entire pipeline will be completed.  
In case the color of the header will change to "green"  you will know that the pipeline
completed successfully. You may also verify that your app is ready for demo or deployment.

![](https://raw.githubusercontent.com/art-101/images/master/JenkinsBlueOceanPipelineDemo-57.png)

Switch to the "Tests" tab and verify that all tests had passed.  
You may observe also the time of execution for every test.

![](https://raw.githubusercontent.com/art-101/images/master/JenkinsBlueOceanTests-57.png)

Verify that you can view performance of all jobs for different steps in the pipeline
![Jenkins-BlueOcean Stage View](https://raw.githubusercontent.com/art-101/images/master/JenkinsBlueOceanStageView.png)

After clicking on specific job you will be able to see more details about every executed step in the pipeline

![Jenkins-BlueOcean Pipeline Steps](https://raw.githubusercontent.com/art-101/images/master/JenkinsBlueOceanPipelineSteps.png)


