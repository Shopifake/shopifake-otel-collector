# OpenTelemetry Collector for k3s

This repo contains Helm values for deploying a minimal OpenTelemetry Collector that:
- receives OTLP (gRPC + HTTP) from applications,
- exposes metrics in Prometheus format on port 8888.

## Install

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
  -n observability \
  --create-namespace \
  -f values.yaml
```

## Architecture

```
Applications → OTLP (gRPC:4317 / HTTP:4318) → OpenTelemetry Collector → Prometheus (port 8888)
```

## Access

```bash
kubectl port-forward -n observability svc/otel-collector 4317:4317
kubectl port-forward -n observability svc/otel-collector 4318:4318
kubectl port-forward -n observability svc/otel-collector 8888:8888
```
