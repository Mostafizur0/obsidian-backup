https://tamimehsan.github.io/interview-questions-bangladesh/
[[Kubernetes]]

1. Your pod keeps getting stuck in CrashLoopBackOff, but logs show no errors. How would you approach debugging and resolution?  
  
2. You have a StatefulSet deployed with persistent volumes, and one of the pods is not recreating properly after deletion. What could be the reasons, and how do you fix it without data loss?  
  
3. Your cluster autoscaler is not scaling up even though pods are in Pending state. What would you investigate?  
  
4. A network policy is blocking traffic between services in different namespaces. How would you design and debug the policy to allow only specific communication paths?  
  
5. One of your microservices has to connect to an external database via a VPN inside the cluster. How would you architect this in Kubernetes with HA and security in mind?  
  
6. You're running a multi-tenant platform on a single EKS cluster. How do you isolate workloads and ensure security, quotas, and observability for each tenant?  
  
7. You notice the kubelet is constantly restarting on a particular node. What steps would you take to isolate the issue and ensure node stability?  
  
8. A critical pod in production gets evicted due to node pressure. How would you prevent this from happening again, and how do QoS classes play a role?  
  
9. You need to deploy a service that requires TCP and UDP on the same port. How would you configure this in Kubernetes using Services and Ingress?  
  
10. An application upgrade caused downtime even though you had rolling updates configured. What advanced strategies would you apply to ensure zero-downtime deployments next time?  
     https://dev.to/zopdev/achieve-zero-downtime-deployment-strategies-and-best-practices-36ea
11. Your service mesh sidecar (e.g., Istio Envoy) is consuming more resources than the app itself. How do you analyze and optimize this setup?  
  
12. You need to create a Kubernetes operator to automate complex application lifecycle events. How do you design the CRD and controller loop logic?  
  
13. Multiple nodes are showing high disk IO usage due to container logs. What Kubernetes features or practices can you apply to avoid this scenario?  
  
14. Your Kubernetes cluster's etcd performance is degrading. What are the root causes and how do you ensure etcd high availability and tuning?  
  
15. You want to enforce that all images used in the cluster must come from a trusted internal registry. How do you implement this at the policy level?  
  
16. You're managing multi-region deployments using a single Kubernetes control plane. What architectural considerations must you address to avoid cross-region latency and single points of failure?
17. What happend if a pod lost connection with the api server / control plane?
18. kubectl explain, describe, edit, replace, scale, api-resources command to debug issue
19. what happend if the selector and label do not match for replicaset definition? will give an error about label mismatch
20. Can a pod without toleration be scheduled in a tainted node? no, scheduled pod must have relevant toleration.
21. Describe your knowledge of container orchestration tools like Kubernetes and how you would use them in AWS.
22. What is Kubernetes, and why is it important for container orchestration?
23. Explain the concept of a Kubernetes pod.
24. How does Kubernetes handle container scaling?
25. What is a Kubernetes service, and why is it useful?
26. Describe the role of a Kubernetes controller
27. What are labels and selectors in Kubernetes
28. How do you create a deployment in Kubernetes
29. What is a Kubernetes namespace, and why would you use it?
30. How does Kubernetes manage secrets and configuration data?
31. What is the difference between a StatefulSet and a Deployment in Kubernetes?
32. What is the difference between a Kubernetes deployment and a Kubernetes pod?
33. How do you expose a Kubernetes service externally?
34. What are liveness and readiness probes in Kubernetes, and why are they important?
35. Describe the concept of a Kubernetes secret and its use cases.
36. How can you upgrade a Kubernetes cluster to a new version?
37. What is a Kubernetes persistent volume (PV), and how does it differ from a persistent volume claim (PVC)?
38. How do you manage configuration files (such as YAML manifests) for Kubernetes resources?
39. What is the purpose of a Kubernetes init container?
40. Explain the concept of a Kubernetes daemon set.
41. How can you perform rolling restarts for pods in a Kubernetes deployment?
42. Explain the concept of a Kubernetes replica set.
43. How do you perform rolling updates in Kubernetes?
44. What is a Kubernetes ingress, and how does it work?
45. Describe the role of a Kubernetes scheduler.
46. How do you troubleshoot a pod that is not running as expected?
47. What are Kubernetes resource quotas, and how do they impact cluster management?
48. How can you secure communication between Kubernetes components?
49. What is a Kubernetes ConfigMap, and how do you use it?
50. Discuss the benefits of using Helm for managing Kubernetes applications
51. How do you monitor and visualize Kubernetes cluster health?
52. What is a Kubernetes StatefulSet, and when would you use it?
53. How do you handle secrets and sensitive data in Kubernetes securely?
54. Discuss the benefits and drawbacks of using Helm charts for application deployment.
55. What is a Kubernetes custom resource (CR), and how can you create one?
56. How do you set resource limits and requests for containers in a Kubernetes pod?
57. Describe the process of setting up a Kubernetes ingress controller.
58. What is the role of a Kubernetes network policy, and how does it enhance security?
59. How can you horizontally autoscale a Kubernetes deployment based on CPU utilization?
60. Explain the concept of Kubernetes affinity and anti-affinity rules
61. How do you troubleshoot and diagnose performance issues in a Kubernetes cluster?
62. Explain the concept of a Kubernetes custom resource definition (CRD)
63. How do you handle rolling back a failed deployment in Kubernetes?
64. Discuss the challenges of managing stateful applications in Kubernetes.
65. What is the role of a Kubernetes operator?
66. How can you optimize resource utilization in a large-scale Kubernetes cluster?
67. Describe the process of setting up a multi-cluster Kubernetes federation.
68. How do you implement network policies in Kubernetes for security?
69. What are the differences between Helm v2 and Helm v3?
70. Discuss the use of Kubernetes Operators for managing databases.
71. How would you design a highly available and fault-tolerant Kubernetes architecture?
72. What is the role of a Kubernetes admission controller, and how can you customize it?
73. Discuss the use of Kubernetes custom metrics for autoscaling.
74. How do you manage multi-tenancy in a large Kubernetes cluster?
75. What is the difference between a Kubernetes job and a Kubernetes cron job?
76. How can you achieve high availability for etcd in a Kubernetes control plane
77. Describe the process of setting up a Kubernetes federation for global deployments.
78. What are the best practices for securing Kubernetes API server endpoints?
79. How do you handle rolling updates for stateful applications in Kubernetes?
80. Discuss the use of Kubernetes Operators for managing complex applications.
81. How would you design a disaster recovery strategy for a critical Kubernetes workload?
82. 