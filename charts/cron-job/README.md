# Cron job chart

This chart creates a CronJob and can populate its container environment from
AWS Secrets Manager through the External Secrets Operator.

## Container image

Configure the image using the standard repository, tag, and pull policy fields:

```yaml
image:
  repository: registry.example.com/my-cron-job
  tag: "1.0.0"
  pullPolicy: IfNotPresent
```

The repository and tag are required. The chart uses the image's entrypoint by
default. To override it, provide a command:

```yaml
command:
  - /bin/sh
  - -c
  - echo "Hello from the CronJob"
```

## AWS Secrets Manager

List the secrets to synchronize:

```yaml
awsSecretsManager:
  - name: endpoints
    region: eu-west-2
    secretName: /workload/my-cron-job/prod/endpoints
  - name: api-token
    region: eu-west-2
    secretName: /workload/my-cron-job/prod/api-token
    key: API_TOKEN
```

Each distinct region creates one `SecretStore` named `aws-<region>`. The
entry's `name` is used for the `ExternalSecret`, target `Secret`, and
`envFrom.secretRef`.

When `key` is omitted, the remote value must be a JSON object. Its top-level
keys become keys in the generated Kubernetes Secret.

When `key` is supplied, the complete remote value is stored under that key and
`envFrom` exposes it to the container as an environment variable. Use a key
that is valid for both Kubernetes Secrets and environment variable names.
