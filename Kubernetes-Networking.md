# Understanding Kubernetes Networking in 30 minutes by CNCF
- [Reference](https://www.youtube.com/watch?v=Mj04QOqAaJ8)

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