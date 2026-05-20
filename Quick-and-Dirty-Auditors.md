I asked Claude to write some auditors to help identify problems in the TEI encoding. They need work, but you might find their output useful or interesting as-is.

```sh
pdm run python src/python/run_audit.py --output-dir /tmp/audit ~/repos/gh/PerseusDLCode/MinimumViablePerseus/data/First1KGreek/data/
```