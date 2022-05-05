Log in to the instance where you were assigned a public domain. (public domain of the VM)

1. Setting up SSH:

Copy the public key from your local machine to authorized keys in your remote machine.
   To find the public key of your machine type in the below command


```cat ~/.ssh/id_rsa.pub
```
Paste the content to the authorized keys file on your remote. (Run this on your remote machine)

```vi ~/.ssh/authorized_keys```

Paste the public key

Configuring cloudmon
We took the cloudmon zip from Isuru and can be found here:

```https://airavata.slack.com/files/U030JR7JXDF/F03CA28HZ6J/cloudman.zip```

<img width="1436" alt="Screenshot 2022-05-05 at 12 15 32 PM" src="https://user-images.githubusercontent.com/26362322/166976784-62a433c2-495b-459c-a3cb-b461c1fb715e.png">

2. Modify the sample.ini file present in the Inventory/sample.ini

Update the agent and controllers to your domain name.
Update ansible user to exouser/ubuntu.
Update ansible password to passphrase.
Uncomment the last line and put the path to your public key.
Below is the file we had after updating all the details.

<img width="471" alt="Screenshot 2022-05-05 at 12 57 16 PM" src="https://user-images.githubusercontent.com/26362322/166976870-4f90f70f-f99d-41fb-a4b7-b5579dce9cfc.png">


3. Open a terminal in the cloudman-boot folder. Create a virtual environment and activate it.

```
python -m venv custos-test
source custos-test/bin/activate
```

Install and Run the ansible
pip install ansible

```
ansible-playbook -i inventory/sample.ini  playbook.yml  
```

This will set up Helm, Rancher, cloudmon. It also setups Kubernetes secrets, and certificate setup.You should get the output something similar to this:
<img width="1149" alt="CloudManImage1" src="https://user-images.githubusercontent.com/26362322/166975737-d2c9c764-b0c1-4901-876c-32d8f8c43d49.png">


4.Setting up rancher
Login to the Jetstream VM. Run the below commands
```
helm repo add rancher https://releases.rancher.com/server-charts/stable
kubectl create namespace cattle-system
helm repo update
```
And finally Replace the hostname with your hostname and your email.
```
helm install -n cattle-system rancher rancher/rancher --set hostname=<HOSTNAME> --set ingress.tls.source=letsEncrypt --set 
```
You should get the below output : 

<img width="653" alt="Rancher2" src="https://user-images.githubusercontent.com/26362322/166976056-af42afde-ce22-4e9f-ae2a-adf55f805836.png">


4.2 Checking if everything is setup. After you run the below command you should see everything in running and completed state.

```kubectl get all --all-namespaces ```
4.3 Accessing the rancher from the browser: After type in below command you should see inginx-ngress-controller with a type Load balancer. Get the node ports starting >30000.

```kubectl get services  -n ingress-nginx```

Try to access the URL https://your-domain-name:nodeport

Known issue
There is a good chance that you get a certificate error when you try to access the URL. One fix is to install ingress-nginx-controller again.

Run the below commands to remove ingress-nginx.

 helm delete ingress-nginx -n ingress-nginx
**Wait till all the resources of ingress-nginx are deleted. You can continuously ping with the below command to check if there are any resources available. **
```kubectl get all -n ingress-nginx```
And run the below command to install ingress-nginx

```kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml```
** Wait till all the services are up of ingress-nginx. You can continuously check using the same command. **

```kubectl get all -n ingress-nginx```
Now again find the node port using the above command. The node port might change since we re-installed the nginx-ingress service.

nginx

Try to access the URL again https://domainname:nodeport.

Create password and you are ready to setup kubernetes cluster. Note: The username will be 'admin'. kubectl get all --all-namespaces