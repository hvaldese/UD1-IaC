# CloudGaming · Plataforma de juego remoto · Equipo 4

Repositorio único del proyecto transversal, con una carpeta por unidad didáctica:

| Unidad | Contenido | Dónde |
|---|---|---|
| UD1 · Infraestructura como código | Plantilla CloudFormation: VPC, Security Group, EC2 y S3 | Esta raíz: `cloudformation/`, `documentacion/`, `evidencias/` (instrucciones a continuación) |
| UD2 · Mensajería asíncrona | Topic SNS, colas SQS con filtros, DLQ y CloudWatch | Carpeta [`UD2-Mensajeria/`](UD2-Mensajeria/) |

---

# UD1-IaC · CloudGaming: infraestructura base con AWS CloudFormation

**Módulo:** 5164 – Despliegue de servicios administrados en la nube · **UD1:** Infraestructura como código · **RA1**
**Equipo 4:** Héctor Valdés Escobar · Daniel Ángel Deac · Óscar Sánchez Martín · Alejandra Varona Gaviria · Pau Valls Gómez

Plantilla CloudFormation que despliega la infraestructura base de la plataforma de juego remoto CloudGaming:
VPC propia con subred pública, Internet Gateway y tabla de rutas, Security Group solo con HTTP,
instancia EC2 (nodo de sesión con Apache) y bucket S3 privado para catálogo y copias.

## Estructura
```
cloudformation/   infraestructura.yaml y ficheros de parámetros (dev, actualización, prod)
documentacion/    diagrama de arquitectura y memoria en PDF
evidencias/       capturas de cada fase
```

## Requisitos
- Sesión activa de AWS Academy Learner Lab en **us-east-1**.
- AWS CLI (AWS CloudShell o terminal del laboratorio), autenticada con las credenciales temporales del laboratorio.
- No se crean identidades IAM: la instancia usa el perfil existente `LabInstanceProfile`. La plantilla no contiene secretos.

## 1. Validar
```bash
export STACK=cloudgaming-dev
export TPL=cloudformation/infraestructura.yaml
aws cloudformation validate-template --template-body file://$TPL
```

## 2. Planificar y desplegar
```bash
aws cloudformation create-change-set --stack-name $STACK --change-set-name cs-01-creacion \
  --change-set-type CREATE --template-body file://$TPL \
  --parameters file://cloudformation/parametros-ejemplo.json
aws cloudformation describe-change-set --stack-name $STACK --change-set-name cs-01-creacion
aws cloudformation execute-change-set --stack-name $STACK --change-set-name cs-01-creacion
aws cloudformation wait stack-create-complete --stack-name $STACK
```

## 3. Verificar
```bash
aws cloudformation describe-stacks --stack-name $STACK --query "Stacks[0].Outputs" --output table
```
Abrir el Output `WebUrl` en el navegador: debe aparecer la página del nodo CloudGaming.

## 4. Actualizar (Version 1.0 → 1.1)
```bash
aws cloudformation create-change-set --stack-name $STACK --change-set-name cs-02-version-1-1 \
  --template-body file://$TPL --parameters file://cloudformation/parametros-actualizacion.json
aws cloudformation describe-change-set --stack-name $STACK --change-set-name cs-02-version-1-1
aws cloudformation execute-change-set --stack-name $STACK --change-set-name cs-02-version-1-1
aws cloudformation wait stack-update-complete --stack-name $STACK
```

## 5. Reutilizar en otro entorno
Desplegar la misma plantilla con `parametros-prod.json` y el nombre de stack `cloudgaming-prod`.

## 6. Eliminar
El bucket tiene versionado: hay que vaciarlo (con todas sus versiones) antes de borrar el stack.
```bash
B=$(aws cloudformation describe-stacks --stack-name $STACK --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text)
python3 -c "import boto3,sys; boto3.resource('s3').Bucket(sys.argv[1]).object_versions.delete()" $B
aws cloudformation delete-stack --stack-name $STACK
aws cloudformation wait stack-delete-complete --stack-name $STACK
```

## Uso de IA
Se ha utilizado Claude (Anthropic) como apoyo para la estructura de la plantilla y la documentación.
El equipo revisó cada recurso, validó la plantilla y comprobó su funcionamiento con un despliegue real en Learner Lab.
