Great Kubernetes tutorial: https://www.youtube.com/watch?v=s_o8dwzRlu4

Kubernetes documentation: https://kubernetes.io/docs/home/

---------------------- Course commands -----------------

brew install kubectl <br>
pip3 install aws <br>
pip3 install awscli <br>
aws eks update-kubeconfig --name k8s-training --region us-east-1 <br>
kubectl cluster-info <br> <br>

kubectl get pod <br>
kubectl apply -f my_first_kube_pod.yaml <br>
kubectl delete -f my_first_kube_pod.yaml <br>
kubectl logs nginx-yossi <br>

kubectl get deployment <br>
kubectl apply -f my_first_kube_deployment.yaml <br>
kubectl apply -f my_first_kube_deployment.yaml --force #override the exist one<br>
kubectl get deployment nginx-yossi -o yaml <br>
kubectl describe deployment {deployment_name} <br>
kubectl set image deployments nginx-yossi nginx=nginx:latest <br>

kubectl get rs #rs=replica set<br>

<b>working with namespaces</b> <br>
kubectl create ns yossi #define a namespace named yossi <br>
kubectl config set-context --current --namespace=yossi #define a namespace and then I'll see only my resources <br>
kubectl get deployment -n default #shows all the deployments without taking into account my namespace <br>
kubectl get svc -n default #shows all the services without taking into account my namespace <br>

kubectl exec -it <pod_name> # get into the pod


---------------------- End of course commands -----------------

Before installing kubectl you need to install Linux on your machine.<br<
[https://github.com/yoss123/test-automation-repo/wiki/How-to-install-Ubuntu-on-Windows](https://github.com/yoss123/test-automation-repo/wiki/How-to-install-Ubuntu-on-Windows)

Install kubectl (Kubernetes command-line tool) from the next link:<br>
[https://kubernetes.io/docs/tasks/tools/#kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)<br>
In order for kubectl to find and access a Kubernetes cluster, it needs a kubeconfig file. Open ticket to DevOps team to send you this file to install it on your machine (kubecfg.yaml).<br>

**Some commands to work with Kubernetes pods:**<br>
To get the list of pods (in our application, pod contains a micro-service):<br>
kubectl get pods -n pcn-qa

To view the logs of a pod (there's a log rotation so you'll see the logs starting about 10 or 20 minutes ago or whatever defined by the admin):<br>
kubectl logs -f [pod_name] -n [namespace]<br>
For example:<br>
kubectl logs -f manager-api-799cfc5c57-66r7d -n pcn-qa <br>
To quite showing the log tail press on CTRL+C 

To print the logs into a windows file:<br>
kubectl logs -f [pod_name] -n [namespace] > /mnt/[path to file]<br>
For example:<br>
kubectl logs -f manager-api-int-864f764f67-slsnx -n pcn-qa > /mnt/c/AnyClip/temp/logOfPublisher.txt 

To view the logs filtered by specific text: (the filter command is a Linux command and not kubectl command)<br>
kubectl logs -f [pod_name] -n [namespace] | grep "[text_to_filter]"<br>
For example:<br>
kubectl logs -f manager-api-799cfc5c57-66r7d -n pcn-qa | grep "GET /version"

**Some useful Linux commands**<br>
**PWD** - current working directory (folder) you’re in<br>
**CD** - To navigate through the Linux files and directories<br>
CD /mnt/[windows_path] - moving from Linux home directory to Windows directory which the Linux is installed on. For example, CD /mnt/c/AnyClip - moving to c/AnyClip directory in Windows<br>
**ls** - used to view the contents of a directory.<br>
ls -al - will list the files and directories with detailed information like the permissions, size, owner, etc.<br>
[For more useful Linus commands click here](https://www.hostinger.com/tutorials/linux-commands)

---------------------- Working with OpenLens - most popular Kubernetes IDE -----------------

Note that there is another K8s tool that can be used via terminal named **K9s**.<br><br>
<b>Download and install OpenLens + add extension</b><br>
Go to [OpenLens](https://github.com/MuhammedKalkan/OpenLens?tab=readme-ov-file#installation) (Free edition of the app) and make sure to follow the steps as detailed there. In case brew installation fails, follow the download binary installation (make sure to download the correct dmg file, depends if you’re using intel or arm mac processor.<br>
After installing OpenLens, open it and go to extension tab in the menu. In the extension url input paste @alebcay/openlens-node-pod-menu and click the Install button. App might berserk after you install, so it’s recommend to restart it.<br>
Now you should have all action items for the pod
