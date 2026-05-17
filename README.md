# Kubernetes-learning
### Topic 1: What is Kubernetes? Why not just Docker?
Docker lets you package one app into a container and run it. That's great — but when you have 50 containers, across 10 servers, and you need them to restart on crash, scale up under load, and talk to each other securely... Docker alone doesn't help. You're stuck managing all that yourself.
Kubernetes (K8s) is a container orchestrator — it automates deploying, scaling, self-healing, and networking containers across a cluster of machines. Think of Docker as a shipping container, and Kubernetes as the port authority that tells every crane, truck, and ship what to do with those containers.
