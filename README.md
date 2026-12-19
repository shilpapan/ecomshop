echo "=== FILES IN ELF PACKAGE ==="
ls node_modules/elf_otel_sdk/
echo "=== README HEAD ==="
head -n 100 node_modules/elf_otel_sdk/README.md 2>/dev/null || echo "no README"
echo "=== ALL ENV VARS AND DEFAULTS ==="
grep -n "process.env\." node_modules/elf_otel_sdk/dist/cjs/index.cjs | head -n 60
echo "=== PATCH CONSOLE ==="
grep -n -i "patchConsole\|PATCH_CONSOLE" node_modules/elf_otel_sdk/dist/cjs/index.cjs | head -n 20
echo "=== EXPORTER ENDPOINT USAGE ==="
grep -n "OTEL_EXPORTER_ENDPOINT\|4318\|exporter" node_modules/elf_otel_sdk/dist/cjs/index.cjs | head -n 40
