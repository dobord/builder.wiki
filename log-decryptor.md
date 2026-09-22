`./scripts/install-log-decryptor.sh`

`.venv-log-decryptor/bin/python scripts/decrypt-builder-logs.py \`
  `--input /path/to/encrypted-artifact.zip \`
  `--private-key ~/builder-ci-log-key.private.b64 \`
  `--output /tmp/builder-ci-logs-RUN_ID`