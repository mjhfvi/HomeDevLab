# Logs

add log event to a runnig pod

```bash
kubectl exec -n <namespace> <pod-name> -- sh -c 'echo "TEST_ERROR: Manual log event" > /proc/1/fd/2'
```

test events

```bash
kubectl get eventbus -n automation

kubectl get pods -n automation

kubectl get eventsource,sensor -n automation
```

chain of events across each component when everything works properly:

1. Grafana UI

• You will see a green "Test notification sent" confirmation banner. (If you get a 4xx or 5xx error here, Grafana cannot reach the EventSource service URL).

1. EventSource Pod Logs

The grafana-webhook-eventsource-... pod receives the HTTP POST and publishes it to the EventBus. Running

```bash
kubectl logs -l eventsource-name=grafana-webhook -n automation
```

will show:
• A log entry indicating a webhook request was received on /grafana.
• A confirmation that the event was successfully dispatched/published to the EventBus.

1. Sensor Pod Logs

The grafana-alert-sensor-... pod picks up the event from the EventBus, validates body.status == "firing" (which Grafana's built-in test payload uses by default), and triggers the action. Running

```bash
kubectl logs -l sensor-name=grafana-alert-sensor -n automation
```

will show:
• Event dependency matched (grafana-dep).
• Trigger run-remediation-job executed successfully.

1. Target Kubernetes Job & Pod

A new Job and Pod will appear in your cluster:

```bash
kubectl get jobs,pods -n automation
```

Use code with caution.
• Job: grafana-remediation-xxxxx with COMPLETIONS: 1/1.
• Pod: grafana-remediation-xxxxx-yyyyy with STATUS: Completed.
• Pod Logs: Checking kubectl logs <pod-name> -n automation will output:text
Triggered by: TestAlert

note: If the Sensor logs show the event matched, but no Job appears, the operate-workflow-sa ServiceAccount is missing RBAC permissions (create on jobs in batch API group).
