# AI marketplace catalog

Workflow reutilizable `.github/workflows/ai-marketplace-catalog.yml`: genera el `catalog.json` de un
marketplace de plugins y skills de IA (con `catalog.py` de ci-scripts) y lo sube a
`s3://<bucket>/<prefix><repo>/catalog.json`, sobrescribiéndolo entero. `<repo>` es el nombre del
repo que llama y **no** es configurable desde la plantilla. (El rol de CI puede escribir en todo el
prefijo: el IAM no lo acota por repo.) Solo publica desde la rama por defecto del repo que llama.

## Uso

Ver `basic-usage.yml`. Dar de alta un marketplace nuevo es copiar ese fichero, poner la rama por
defecto, definir las dos variables de repo y añadir el repo a la confianza del rol de CI (infra).

## Inputs

| Input                | Descripción                                          | Requerido | Default         |
| -------------------- | ---------------------------------------------------- | --------- | --------------- |
| `aws_role_to_assume` | ARN del rol de CI (OIDC) que puede subir el catálogo | ✅        |                 |
| `bucket`             | Bucket del catálogo                                  | ✅        |                 |
| `prefix`             | Prefijo de la clave, acabado en `/`                  | ❌        | `marketplaces/` |
| `aws_region`         | Región del bucket del catálogo                       | ❌        | `eu-west-1`     |

## Secrets

Con `secrets: inherit` llegan solos si están en la org.

| Secret                  | Para qué                                     | Requerido |
| ----------------------- | -------------------------------------------- | --------- |
| `AWS_CI_BUCKET`         | Bucket de ci-scripts                         | ✅        |
| `AWS_CI_BUCKET_REGION`  | Región del bucket de ci-scripts              | ✅        |
| `AWS_ACCESS_KEY_ID`     | Clave con la que se baja ci-scripts          | ✅ (*)    |
| `AWS_SECRET_ACCESS_KEY` | Secreto de esa clave                         | ✅ (*)    |

(*) Declarados opcionales en `workflow_call` pero el job falla al empezar si no llegan: el rol de CI
del catálogo solo puede escribir catálogos, no leer ci-scripts, y en runners de GitHub no hay rol de
instancia.

## Variables de repo

| Variable                     | Valor                         |
| ---------------------------- | ----------------------------- |
| `AI_MARKETPLACE_CI_ROLE_ARN` | ARN del rol de CI del catálogo |
| `AI_MARKETPLACE_BUCKET`      | Nombre del bucket del catálogo |

## Pasos

1. Comprueba que corre en la rama por defecto, que llegan la clave para ci-scripts, el rol y el
   bucket, y que el prefijo no está vacío, no empieza por `/` y acaba en `/`.
2. Hace checkout del repo en `marketplace/` y baja ci-scripts a `ci/scripts`.
3. Ejecuta `catalog.py`. Si el repo no da un catálogo válido, falla aquí con el fichero culpable y
   **no se sube nada**: el catálogo anterior sigue en S3.
4. Asume el rol de CI por OIDC y sube el catálogo (`Content-Type: application/json`).

Una sola ejecución por repo a la vez (`concurrency` por repo, sin cancelar la que corre).

## Troubleshooting

- **`aws_role_to_assume viene vacio` / `bucket viene vacio`:** faltan las variables de repo.
- **`Solo se publica desde la rama por defecto`:** se lanzó a mano desde otra rama.
- **`Falta 'permissions: id-token: write'`:** el workflow que llama no declara el permiso.
- **`AccessDenied` al asumir el rol:** el repo o la rama no están en la confianza del rol de CI.
- **`Faltan AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY`:** el workflow que llama no pasa
  `secrets: inherit` o la org no comparte esos secretos con el repo.
- **`ci/scripts/catalog.py: No such file`:** la versión de ci-scripts publicada aún no trae
  `catalog.py`.
