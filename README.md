# course_ing_cloud
Cloud Engineering Fundamentals


## Repository scope

Learning materials and exercises for Cloud Engineering Fundamentals. Course material and personal work are not represented as a finished product or production-ready deployment.

## Local lab security

The Kubernetes Secret manifests under `modulos/extras/repaso1/` and `modulos/mod3/class5/demo/labipap/` are templates. They now use `stringData` and require a locally supplied `DB_PASSWORD`. Do not apply them unchanged, commit the rendered manifests, or reuse production credentials.

For an isolated authorized lab, export a disposable password securely, then render only the required template through `envsubst` and pipe it directly to kubectl. Confirm the intended cluster and namespace first.

```sh
: "${DB_PASSWORD:?Set a disposable lab password first}"
envsubst '$DB_PASSWORD' < path/to/db-secrets-config.yaml | kubectl apply -f -
```

Use the real manifest path and a lab-only context. If previous credentials were used outside a disposable environment, rotate them. Historical commits may still contain their old values; this change does not purge Git history.
