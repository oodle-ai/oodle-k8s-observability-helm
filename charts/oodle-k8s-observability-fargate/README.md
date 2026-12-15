# Oodle Kubernetes observability for EKS Fargate

One Helm chart that sends an EKS Fargate cluster's metrics, logs and traces to Oodle. For clusters that run on EC2 nodes, use the oodle-k8s-observability chart instead.

## What it installs

- An OpenTelemetry Collector gateway (a Deployment) that collects cluster metrics, plus CPU, memory, disk and network metrics for every pod on every Fargate node, through the Kubernetes API server.
- Settings for Fargate's built-in Fluent Bit log router, so the stdout and stderr of every container in every namespace go to Oodle. No sidecars and no DaemonSets.
- A traces pipeline in the gateway. Applications send OTLP traces to the gateway and need no Oodle API key of their own.
- Kubernetes events, off by default.

## Prerequisites

- Your Oodle instance ID and an Oodle API key.
- The Fargate pod execution role needs outbound HTTPS access to `<OODLE_INSTANCE>-logs.collector.oodle.ai`.

## Install

```bash
kubectl create namespace oodle-monitoring
kubectl create secret generic oodle-api-key \
  --from-literal=apiKey=<OODLE_API_KEY> \
  --namespace oodle-monitoring

helm repo add oodle https://oodle-ai.github.io/helm-charts
helm repo update

helm install oodle-observability-fargate oodle/oodle-k8s-observability-fargate \
  --namespace oodle-monitoring \
  --set oodleConfig.clusterName=<CLUSTER_NAME> \
  --set oodleConfig.oodleInstance=<OODLE_INSTANCE> \
  --set oodleConfig.apiKey=<OODLE_API_KEY>
```

Fargate reads the log router settings only when a pod is scheduled, so restart existing pods after the first install. The log router takes the API key from the `aws-logging` ConfigMap in plain text, a limit of Fargate's managed log router. The gateway reads the key from the `oodle-api-key` Secret.

## Uninstall

```bash
helm uninstall oodle-observability-fargate --namespace oodle-monitoring
```

Uninstall keeps the `aws-observability` namespace and its `aws-logging` ConfigMap, so Fargate pods keep sending logs to Oodle until that ConfigMap is deleted.

## Support

Email support@oodle.ai, or open an issue at https://github.com/oodle-ai/oodle-k8s-observability-helm/issues.
