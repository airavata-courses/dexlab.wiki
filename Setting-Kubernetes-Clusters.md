Goal: To setup a master-worker K8s cluster using Rancher.

Prerequisites: We need 3 VM's. (To be on safer side, anything above 8GB RAM should be sufficient).

Now that we installed Rancher in Step-1. We will setup the Kubernetes cluster from the Rancher UI.

1. Setting up etcd, worker and master. (First VM).

1.First we will login to your Rancher dashboard. Click on Add Cluster at the top of the page. 2.After that we will Select existing nodes. 3.We will give any Cluster Name of our choice and keep everything as default. 4.Then click Next. 5.For the Node Role, we will select etcd, control plane and worker and click on advanced options. (Very Important) 6.After that we will enter the public IP address on any one VM and give a node name. We can ignore the field Node Internal address.

<img width="1171" alt="k1" src="https://user-images.githubusercontent.com/26362322/166979530-62e040ad-d19b-4c61-a5cc-489e029d9682.png">

Now, copy the command and run this command on the VM whose IP address you mentioned.After a minute we will get a message. So the node is registered. After waiting for 5-10 mins, we should see the cluster to be in Active state.


<img width="723" alt="k2" src="https://user-images.githubusercontent.com/26362322/166979870-0971129d-f414-4780-a7c5-2b5cc0172297.png">

So, we have one master and one worker pointing to the same node.

Setting up the remaining workers.
1.Now, on the home screen we will click on three dots of the cluster we setup. Then click on Edit.
<img width="1247" alt="k3" src="https://user-images.githubusercontent.com/26362322/166979954-3bc74fbe-38bb-4d8d-932e-a0faab92b26f.png">

2.Go to the bottom. And now select worker as Node role and update the IP address of a different VM. This VM will act as a worker node.

<img width="1174" alt="k4" src="https://user-images.githubusercontent.com/26362322/166980022-58b12d38-0c61-42da-a09c-416266cf0e70.png">

Copy the command again and run this on the VM (whose IP address we mentioned above). Repeat the above steps for the third VM. Your final dashboard should look something like this.


<img width="1242" alt="k5" src="https://user-images.githubusercontent.com/26362322/166980158-46e5e1e1-6f59-43d0-b7f5-7ff655cf178f.png">


Now, before proceeding to the next steps. We have created 3 partitions to all the VM's for setting up the Databases.
