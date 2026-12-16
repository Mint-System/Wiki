---
kind: howto
section: section
---

Bereitstellung einer Odoo Revision.

## Odoo Revision erstellen

Arbeitsschritte:

- Gemäss <https://odoo.build/Development/#create-odoo-revision> eine neue Odoo Revision erstellen
- Dokumentationen mit neuer Odoo Revision aktualisieren

```bash
OLD="20261123"
NEW="20261215"

sed -i "s/$OLD/$NEW/g" ~/Odoo-Build/images/odoo/README.md
sed -i "s/$OLD/$NEW/g" ~/Kubernetes-Build/task
sed -i "s/$OLD/$NEW/g" ~/Kubernetes-Build/test_gitops/knd/default/odoo/values.yaml
```
