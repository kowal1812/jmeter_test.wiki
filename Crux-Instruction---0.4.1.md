# Instruction

## Create an Azure account

If You use some VS subscription, You need to activate it:

https://my.visualstudio.com/GetHelp

Next in Azure platform You have to create "Azure Active Directory" or add tenant account to exists AD.

Your Subscription should be on Your directory if it is pinned to another account, you need to pin it.

Open Subscriptions -> Enter into your subscription -> Click "Change directory" and choose directory from drop down at right popup (screen below).  

![sub](https://user-images.githubusercontent.com/72003932/97165071-68b85e80-1783-11eb-92d0-2ac6b637974a.png)


### Add "Kubernetes service" (option necessary when using jmeter option in pipeline - this could generate big costs)

Click Kubernetes service on Azure platform - > Click Add -> Select "Add Kubernetes Claster"

Example settings:

![k1-basic](https://user-images.githubusercontent.com/72003932/97155209-47e90c80-1775-11eb-96b4-532ff1f148c6.png)
![k2-node pools](https://user-images.githubusercontent.com/72003932/97155213-49b2d000-1775-11eb-803c-9af47ca994ed.png)
![k3-auth](https://user-images.githubusercontent.com/72003932/97155216-4b7c9380-1775-11eb-8982-5d24ae51db9b.png)
![k4-net](https://user-images.githubusercontent.com/72003932/97155220-4d465700-1775-11eb-8c1b-e1498840a16a.png)
![k5-inte](https://user-images.githubusercontent.com/72003932/97155224-4f101a80-1775-11eb-8332-fc1b53440560.png)

### Add "Resource group" (option necessary when using jmeter-dynamic option in pipeline)

Click "Resource group" on Azure platform -> Click Add

Example settings:

![g1](https://user-images.githubusercontent.com/72003932/97156448-fe012600-1776-11eb-9114-e070d1263932.png)


## Create an Azure DevOps account
### Create a project

### Create a Connections in project

To add connections you have to be on your project in Azure Devops.
Go to "**Project settings**" on the bottom of left menu and in **Pipelines** section enter into "**Service connections**".
We add connections by clicking on the button "**Create service connection**".

4 connections are required for the crux to work properly.
* **GitHub**

![git](https://user-images.githubusercontent.com/72003932/96965344-4537ae80-150c-11eb-954d-87df8e3a78fb.png)

* **DockerHub** (Docker Registry) - use same "Service connection name"

![dockerConn](https://user-images.githubusercontent.com/72003932/96965738-efafd180-150c-11eb-9544-c7509701df02.png)

* **Kubernetes** - connection to your service on azure

![kubernetes](https://user-images.githubusercontent.com/72003932/96966638-6ef1d500-150e-11eb-8438-5e20113ef0f5.png)

* **ARM ** - use same "Service connection name"

![mygroup](https://user-images.githubusercontent.com/72003932/96966694-93e64800-150e-11eb-9253-74a82dd9d910.png)

### **Create Pipelines in Azure DevOps**

In Pipelines section (left menu) click "Create Pipeline".
Select one connect option - in our case we choosing **GitHub**.
Select a repository from your GitHub with jmeter_test - at the begining we could use [jmeter_simple_test](https://github.com/ObjectivityLtd/jmeter_simple_test).
In configure section you can use Yaml file from [jmeter_simple_test](https://github.com/ObjectivityLtd/jmeter_simple_test) by selecting an existing YAML file.

![PIPELINE](https://user-images.githubusercontent.com/72003932/96977611-9dc37780-151d-11eb-85b3-cee0b1abc983.png)

In the review section you have to set proper name to your repository:

    - repository: tests
      type: github
      name: **insert repo name**    _example (ObjectivityLtd/jmeter_simple_test)_

To add a pipeline, run it or save it by clicking on the three dots.

Example run:

![runP](https://user-images.githubusercontent.com/72003932/96989225-ae77eb80-1525-11eb-9e7a-983aa5a8ec81.png)