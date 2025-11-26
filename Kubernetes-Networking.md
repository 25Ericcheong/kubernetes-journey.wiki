# Understanding Kubernetes Networking in 30 minutes by CNCF
- [Reference](https://www.youtube.com/watch?v=Mj04QOqAaJ8)
- Pod, Node and then Cluster
- Container Network Interface (CNI). Plugin that manages network of Pods (does IP address allocation)
- Each node has external IP address
- CNI; how to manage network interface, IP addresses and traffic routing
- Cluster IP and Nodeport; service provide a single IP address. Using a service to contact other nodes
- Nodeport allow ports to be used to represent IP addresses of each nodes internally (Pods should have short life span and will be destroyed and re-created)
- Kube Proxy. Runs on each nodes - routes all traffic to corresponding pods (when renewed)
- CoreDNS used to route traffic when it reached node based on the name
- Network Policy will deny communication between nodes (for security purpooses)
- Several nodes and Kube proxy how they communicate with one and another - Kube proxy communicates with API server to find out what the traffic rules are.

# Kubernetes Networking Explained by Mischa
- [Reference](https://www.youtube.com/watch?v=J8jAzqbXxjE)
- Pod contain multiple Containers (nodes)
- Normally 1 Pod will have 1 Container
- Networking happens in Pod
- Each Pod has their own IP address
- Within a cluster (multiple pods), all Pods can connect with one and another
- To limit network between Pods - lives within namespaces (install Network Policies)
- Can connect 1 Container to another via local host inside a pod
- Outside Pod, use IP address assigned to pods
- Container Network Interface (CNI) used to connect one Pod to another. Networking done on Linux level (via IP tables)
- By default given Flannel, but to use network policies - use `cilium`
- Services. 
- Pod should not have long lifespan. Constantly changing and moving from one pod to another
- IP addresses change all the time
- This is where we use services. We use service instead of IP address to route traffic to pods
- Servie capable of routing traffic to pods (even when new ones are created)
- ClusterIP service used to route traffic to specific pods based on `label`
- Instead of IP addresses. Use `NodePort` to expose a port on each node/pod to allow dirrect acesss. Not recommended
- Load balancer. 

# Deploying first Application
- [Reference](https://www.youtube.com/watch?v=XltFOyGanYE&t=15s)
- Separate copy for dependencies and source code so we cache dependencies when we make changes to source code (save time)
- After creating image, need a way to store and pull during deployment
- Get image into container registry to use as part of deployment in next step
- Example used Docker hub (publicly available)
- Used Kubernetes specific cloud provider. Not relevant anymore. 