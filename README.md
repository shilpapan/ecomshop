echo "=== OLD 1.0.12 ==="
grep -rn "OTEL_PATCH_CONSOLE\|initOtelLogging\|OTEL_EXPORTER_ENDPOINT\|EPAAS_ENV" elf-check/old/package/src | head -n 40
echo "=== NEW 1.0.43 ==="
grep -rn "OTEL_PATCH_CONSOLE\|initOtelLogging\|OTEL_EXPORTER_ENDPOINT\|EPAAS_ENV" elf-check/new/package/src | head -n 40
