# Create an Azure account

If You use some VS subscription, You need to activate it:

https://my.visualstudio.com/GetHelp

Next in Azure platform You have to create "Azure Active Directory" or add tenant account to exists AD.

Your Subscription should be on Your directory if it is pinned to another account, you need to pin it.

Open Subscriptions -> Enter into your subscription -> Click "Change directory" and choose directory from drop down at right popup (screen below).  

![sub](https://user-images.githubusercontent.com/72003932/97165071-68b85e80-1783-11eb-92d0-2ac6b637974a.png)


## Add "Kubernetes service" (option necessary when using jmeter option in pipeline - this could generate big costs)

Click Kubernetes service on Azure platform - > Click Add -> Select "Add Kubernetes Claster"

Example settings:

![k1-basic](https://user-images.githubusercontent.com/72003932/97155209-47e90c80-1775-11eb-96b4-532ff1f148c6.png)
![k2-node pools](https://user-images.githubusercontent.com/72003932/97155213-49b2d000-1775-11eb-803c-9af47ca994ed.png)
![k3-auth](https://user-images.githubusercontent.com/72003932/97155216-4b7c9380-1775-11eb-8982-5d24ae51db9b.png)
![k4-net](https://user-images.githubusercontent.com/72003932/97155220-4d465700-1775-11eb-8c1b-e1498840a16a.png)
![k5-inte](https://user-images.githubusercontent.com/72003932/97155224-4f101a80-1775-11eb-8332-fc1b53440560.png)

## Add "Resource group" (option necessary when using jmeter-dynamic option in pipeline)

Click "Resource group" on Azure platform -> Click Add

Example settings:

![g1](https://user-images.githubusercontent.com/72003932/97156448-fe012600-1776-11eb-9114-e070d1263932.png)
