# Helm chart schema first

- Before adding or changing Helm values, inspect the selected chart version's `values.schema.json`, including referenced dependency schemas. Check every chart being edited; support in one chart does not establish support in another.
- If a schema is unavailable or incomplete, inspect that version's default values and templates to verify supported settings.
- Prefer chart-supported resource configuration, including ExternalSecrets, over separate manifests when it meets the requirement. Validate the resulting values and rendered resources.
