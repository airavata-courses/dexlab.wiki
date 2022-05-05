We tried to deploy the Kubernetes cluster using Rancher but there were many issues with it. I don't have too many hopes with this too. Please read till the end to know whether to use this or not!


You will need the following things:

* Terraform and OpenStack CLI to create instances.
* Ansible to set up Kubernetes.
* Run Kubernetes yaml files to start deployments and services.
* You do not need to have any instances. If you need one it will be mentioned.


Steps:

Use a remote machine to set up Ansible. This can be a small VM only for this purpose. Later you can use this as a JumpHost to add a security layer for your clusters.

Refer this link to download a openrc file to the VM. Run the following command after downloading:


``` source <openrc file name without angle brackets> ```

To test you can run:

``` pip3 install python-openstackclient
openstack flavor list ```


You should see a list of available VMs that you can create.

Run the following command to generate a public IP

``` openstack floating ip create public ```

This is the IP of the master node.

Copy the contents of file into a file on your ansible VM.
Run the following (edit all the fields):

``` export IP=<masterip you generated>
export CLUSTER=<team-name/doesnt matter>
```

Next run the following:

``` bash <file-created-in-step-4> ```

This will take some time. But you should be logged into the master node directly. If not run the following:

```
ssh ubuntu@$IP
sudo su
```

Test the cluster(You will need to be root)

``` kubectl get pods -A ```

The pods should be in a running state.
