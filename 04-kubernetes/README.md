# Kubernetes

Use a disposable cluster. Begin with [Pods](pods/), then inspect the [controllers and update strategies](core-objects/). Compare the [Service selectors](services/) against the Pod labels and review the [Ingress configuration](ingress-configmaps-secrets/).

Apply manifests individually. Several examples intentionally demonstrate failures, including a missing image and a selector mismatch. Supply a fresh secret locally and keep it out of Git. LoadBalancer services can incur charges.
