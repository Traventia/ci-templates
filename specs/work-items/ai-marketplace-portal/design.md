# ai-marketplace-portal · ci-templates

Nota de diseño de la unidad `ci-templates` (DAV-666). Contrato: arq §6 de la feature en harness.

## Qué
Workflow reutilizable `.github/workflows/ai-marketplace-catalog.yml` (`workflow_call`) que genera
el `catalog.json` con `catalog.py` (ci-scripts) y lo sube a `s3://<bucket>/<prefix><repo>/catalog.json`.

## Mapeo del contrato
- Inputs `aws_role_to_assume` y `bucket` (obligatorios), `prefix` (`marketplaces/`) y `aws_region`
  (`eu-west-1`), tal cual.
- Secrets `AWS_CI_BUCKET` y `AWS_CI_BUCKET_REGION` obligatorios para `checkout-ci-scripts`.
- Pasos en el orden del contrato: checkout → ci-scripts → `catalog.py` → rol OIDC → `aws s3 cp`.
  Si `catalog.py` falla, nunca se piden credenciales de escritura (RF-03).
- La clave sale de `github.event.repository.name`; no es un input. `concurrency` por repo.

## Decisiones
- **Credenciales para bajar ci-scripts.** El contrato no dice con qué se lee `ci-scripts.zip`, y el
  rol del catálogo solo tiene `s3:PutObject` en `marketplaces/*`. Se usa la clave estática de la org
  (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, secretos **opcionales** declarados), como el resto de
  plantillas; llega a los dos marketplaces por `secrets: inherit` (comprobado con `gh api`). La
  llamada del contrato y los permisos del rol no cambian.
- **Checkout en `marketplace/`**, para que `ci/` (ci-scripts) no quede dentro del árbol que analiza
  `catalog.py`.
- Comprobación previa: solo rama por defecto (un `workflow_dispatch` desde otra rama no pisa el
  catálogo), clave de ci-scripts presente, inputs no vacíos y `prefix` válido.
- La garantía «cada repo su clave» es de la plantilla, no del IAM (riesgo ya listado en arq §9).
- `cancel-in-progress: false`: dos pushes seguidos publican en orden; el último gana.

## Descartado
- Dar al rol del catálogo `s3:GetObject` sobre el bucket de ci-scripts: amplía el rol más allá de
  RF-24 y obliga a tocar iac.
- Input `key`/`marketplace_id`: rompería la garantía de que cada repo solo escribe su clave.
