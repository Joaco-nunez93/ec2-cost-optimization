<div align="center">

# ⚡ AWS EC2 Cost Optimization Lab

<img src="https://compote.slate.com/images/2119ff95-86f2-4546-a8fd-7b70ec58c9c6.jpeg?crop=1560%2C1040%2Cx0%2Cy0&width=370" alt="AWS Serverless" width="600"/>

### Aplicación serverless construida con **AWS SAM** que automatiza el **encendido y apagado programado** de instancias EC2 usando **EventBridge** y **Lambda** para optimizar costos en ambientes de desarrollo y testing.

[![AWS SAM](https://img.shields.io/badge/AWS-SAM-orange?style=for-the-badge&logo=amazonaws)](https://aws.amazon.com/serverless/sam/)
[![Lambda](https://img.shields.io/badge/AWS-Lambda-orange?style=for-the-badge&logo=awslambda)](https://aws.amazon.com/lambda/)
[![EventBridge](https://img.shields.io/badge/Amazon-EventBridge-FF4F8B?style=for-the-badge&logo=amazonaws)](https://aws.amazon.com/eventbridge/)
[![EC2](https://img.shields.io/badge/Amazon-EC2-FF9900?style=for-the-badge&logo=amazonec2)](https://aws.amazon.com/ec2/)
[![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)

</div>

---

## 📋 Overview

Este repositorio contiene un laboratorio práctico que demuestra **estrategias de optimización de costos** en AWS mediante la automatización del ciclo de vida de instancias EC2. El proyecto implementa una función Lambda que inicia y detiene instancias EC2 basándose en tags de ambiente, programada mediante reglas de Amazon EventBridge.

**Problema de negocio:**
- Instancias EC2 de desarrollo/testing ejecutándose 24/7
- Costos innecesarios fuera de horario laboral (noches y fines de semana)
- Necesidad de mantener instancias de producción siempre disponibles

**Solución implementada:**
1. **EventBridge** programa dos reglas: una a las 9:00 AM (encender) y otra a las 5:00 PM (apagar)
2. Cada regla invoca la **función Lambda** `EC2StartStopFunction` con un payload JSON
3. Lambda filtra instancias por tags (`env=dev` o `env=test`)
4. Lambda ejecuta `StartInstances` o `StopInstances` según la acción
5. Las instancias de producción (`env=prod`) **no son afectadas** y permanecen 24/7
6. Todos los eventos quedan registrados en **CloudWatch Logs** con formato JSON estructurado

**Características principales:**
- ✅ **Programación Automática**: EventBridge con expresiones cron para horarios laborales
- ✅ **Filtrado por Tags**: Solo afecta instancias con tags específicos (dev, test)
- ✅ **Protección de Producción**: Instancias `env=prod` nunca son tocadas
- ✅ **Logs Estructurados**: JSON con filtros aplicados e IDs de instancias
- ✅ **Infrastructure as Code**: Infraestructura completamente definida con SAM
- ✅ **Mínimos Permisos**: IAM con principio de least privilege
- ✅ **Trazabilidad**: AWS X-Ray habilitado para debugging

## 🏗️ Arquitectura & Tecnologías

### **Diagrama de Arquitectura**

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        INFRAESTRUCTURA INICIAL                            │
│                   (Desplegada via CloudFormation Stack)                   │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                            VPC                                       │ │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │ │
│  │  │ EC2 Instance│ │ EC2 Instance│ │ EC2 Instance│ │ EC2 Instance│    │ │
│  │  │  env=dev    │ │  env=dev    │ │  env=test   │ │  env=prod   │    │ │
│  │  │  (afectada) │ │  (afectada) │ │  (afectada) │ │  (24/7) ⚡  │    │ │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     AUTOMATIZACIÓN (AWS SAM Stack)                        │
│                                                                           │
│   ┌─────────────────────────────────────────────────────────────────┐    │
│   │                      Amazon EventBridge                          │    │
│   │                                                                  │    │
│   │  ┌─────────────────────────┐  ┌─────────────────────────┐       │    │
│   │  │  StartEC2InstancesRule  │  │  StopEC2InstancesRule   │       │    │
│   │  │                         │  │                         │       │    │
│   │  │  ⏰ cron(0 9 * * ? *)   │  │  ⏰ cron(0 17 * * ? *)  │       │    │
│   │  │      (9:00 AM UTC)      │  │      (5:00 PM UTC)      │       │    │
│   │  │                         │  │                         │       │    │
│   │  │  Input JSON:            │  │  Input JSON:            │       │    │
│   │  │  {                      │  │  {                      │       │    │
│   │  │   "action": "start",    │  │   "action": "stop",     │       │    │
│   │  │   "tags": {             │  │   "tags": {             │       │    │
│   │  │     "env": "dev,test"   │  │     "env": "dev,test"   │       │    │
│   │  │   }                     │  │   }                     │       │    │
│   │  │  }                      │  │  }                      │       │    │
│   │  └───────────┬─────────────┘  └───────────┬─────────────┘       │    │
│   └──────────────┼────────────────────────────┼─────────────────────┘    │
│                  │                            │                           │
│                  ▼                            ▼                           │
│   ┌─────────────────────────────────────────────────────────────────┐    │
│   │                   EC2StartStopFunction                           │    │
│   │                       (AWS Lambda)                               │    │
│   │                                                                  │    │
│   │  ┌────────────────────────────────────────────────────────────┐ │    │
│   │  │  1. Parsea event.action y event.tags                       │ │    │
│   │  │  2. Construye filtros: tag:env = ["dev", "test"]           │ │    │
│   │  │  3. DescribeInstances → obtiene IDs de instancias          │ │    │
│   │  │  4. Si action="start" → StartInstances                     │ │    │
│   │  │     Si action="stop"  → StopInstances                      │ │    │
│   │  │  5. Loguea resultado en CloudWatch (JSON estructurado)     │ │    │
│   │  └────────────────────────────────────────────────────────────┘ │    │
│   │                                                                  │    │
│   │  Permisos IAM:                                                   │    │
│   │  ✓ ec2:DescribeInstances                                        │    │
│   │  ✓ ec2:StartInstances                                           │    │
│   │  ✓ ec2:StopInstances                                            │    │
│   └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│   ┌─────────────────────────────────────────────────────────────────┐    │
│   │                    CloudWatch Logs                               │    │
│   │              (Observabilidad y Debugging)                        │    │
│   └─────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────┘
```

### **Core Technologies**

- **AWS SAM CLI** - Framework de desarrollo serverless basado en CloudFormation
- **AWS Lambda** - Función serverless para gestionar instancias EC2
- **Amazon EventBridge** - Programador de eventos con expresiones cron
- **Amazon EC2** - Instancias virtuales a gestionar
- **AWS CloudFormation** - Motor subyacente para provisionamiento de recursos
- **CloudWatch Logs** - Monitoreo con logs estructurados en JSON
- **AWS X-Ray** - Trazabilidad distribuida
- **Node.js 22.x** - Runtime moderno para Lambda
- **AWS SDK v3** - SDK modular para JavaScript

### **AWS Services**

| Servicio | Propósito | Configuración Clave |
|----------|-----------|---------------------|
| **EventBridge Rule (Start)** | Encender instancias a las 9 AM | `cron(0 9 * * ? *)` |
| **EventBridge Rule (Stop)** | Apagar instancias a las 5 PM | `cron(0 17 * * ? *)` |
| **Lambda Function** | Ejecutar Start/Stop de EC2 | 128 MB RAM, 10s timeout |
| **IAM Policy** | Permisos mínimos para EC2 | DescribeInstances, Start/Stop |
| **CloudWatch Logs** | Logs estructurados JSON | X-Ray enabled |

### **Development Tools**

- **AWS SAM CLI** - Herramienta de desarrollo local y deployment
- **AWS CLI** - Gestión de recursos y testing
- **npm** - Gestor de paquetes para dependencias
- **Mocha + Chai** - Framework de testing (opcional)

## 📁 Estructura del Proyecto

```
ec2-cost-optimization/
│
├── ec2-automation/                  # Código de la función Lambda
│   ├── app.mjs                      # Handler principal con lógica EC2
│   ├── package.json                 # Dependencias de Node.js
│   └── tests/                       # Tests unitarios
│       └── unit/
│           └── test-handler.mjs     # Tests con Mocha/Chai
│
├── events/                          # Eventos de prueba
│   └── event.json                   # Evento de ejemplo para testing local
│
├── .aws-sam/                        # Build output (gitignored)
│   ├── build/                       # Código empaquetado para deployment
│   └── build.toml                   # Configuración de build
│
├── template.yaml                    # Plantilla SAM (infraestructura completa)
├── samconfig.toml                   # Configuración de despliegue SAM
└── README.md                        # Este archivo
```

### **Separación de Responsabilidades**

| Directorio | Propósito | Se despliega a AWS |
|------------|-----------|-------------------|
| `ec2-automation/` | Código fuente de Lambda | ✅ Sí |
| `events/` | Eventos de prueba local | ❌ No |
| `.aws-sam/` | Build artifacts | ❌ No (Git ignored) |
| `template.yaml` | Infraestructura | ✅ Sí (como CloudFormation) |

## ✨ Componentes Clave

### **1️⃣ Template SAM** (`template.yaml`)

El archivo `template.yaml` define toda la infraestructura del proyecto usando la sintaxis de AWS SAM.

#### **Configuración Global**

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Globals:
  Function:
    Timeout: 10              # Timeout de 10 segundos
    Tracing: Active          # AWS X-Ray habilitado
    LoggingConfig:
      LogFormat: JSON        # Logs estructurados
  Api:
    TracingEnabled: true
```

| Configuración | Valor | Propósito |
|---------------|-------|-----------|
| `Timeout` | 10 segundos | Tiempo máximo de ejecución de la Lambda |
| `Tracing: Active` | Habilitado | Integración con **AWS X-Ray** para trazabilidad |
| `LogFormat: JSON` | JSON estructurado | Logs parseables automáticamente en CloudWatch Insights |

#### **Recursos Principales**

```yaml
Resources:
  EC2StartStopFunction:        # Función Lambda principal
  StartEC2InstancesRule:       # Regla EventBridge (9:00 AM)
  StopEC2InstancesRule:        # Regla EventBridge (5:00 PM)
  EventBridgeLambdaPermissionStart:  # Permiso invocación (start)
  EventBridgeLambdaPermissionStop:   # Permiso invocación (stop)
```

---

### **2️⃣ Función Lambda** (`EC2StartStopFunction`)

```yaml
EC2StartStopFunction:
  Type: AWS::Serverless::Function
  Properties:
    CodeUri: ec2-automation/
    FunctionName: EC2StartStopFunction
    Handler: app.lambdaHandler
    Runtime: nodejs22.x
    MemorySize: 128
    Policies:
    - Version: '2012-10-17'
      Statement:
      - Effect: Allow
        Action:
        - ec2:StartInstances
        - ec2:StopInstances
        - ec2:DescribeInstances
        Resource: '*'
```

**Configuración Detallada:**

| Propiedad | Valor | Explicación |
|-----------|-------|-------------|
| `FunctionName` | `EC2StartStopFunction` | Nombre de la función Lambda |
| `Runtime` | `nodejs22.x` | Node.js 22 (última LTS) |
| `Handler` | `app.lambdaHandler` | Función exportada en `app.mjs` |
| `MemorySize` | `128 MB` | Mínimo necesario (también determina CPU proporcionalmente) |
| `Policies` | IAM inline | Permisos mínimos para gestionar EC2 |

> [!IMPORTANT]
> **Políticas IAM**: La función solo tiene permisos para:
> - `ec2:DescribeInstances` → Buscar instancias por tags
> - `ec2:StartInstances` → Encender instancias
> - `ec2:StopInstances` → Apagar instancias
>
> Sigue el principio de **mínimo privilegio**.

**Código de la Función** (`ec2-automation/app.mjs`):

```javascript
import { EC2Client, DescribeInstancesCommand, StartInstancesCommand, StopInstancesCommand } from "@aws-sdk/client-ec2";

const ec2 = new EC2Client({});
const log = (level, message, data = {}) => {
  console.log({ level, message, ...data });
};

export const lambdaHandler = async (event) => {
  const action = event.action || "stop";
  const tags = event.tags || { env: "dev,test" };

  // Construye filtros dinámicamente basado en tags
  const filters = Object.entries(tags).map(([key, value]) => ({
    Name: `tag:${key}`,
    Values: value.split(","),
  }));

  try {
    log("INFO", "Fetching EC2 instances with specified tags", { filters });

    // Busca instancias que coincidan con los filtros
    const data = await ec2.send(new DescribeInstancesCommand({ Filters: filters }));
    const instanceIds = data.Reservations.flatMap((reservation) =>
      reservation.Instances.map((instance) => instance.InstanceId)
    );

    if (instanceIds.length > 0) {
      log("INFO", `Instances identified for ${action}`, { instanceIds });

      if (action === "start") {
        await ec2.send(new StartInstancesCommand({ InstanceIds: instanceIds }));
        log("INFO", "Instances started successfully", { instanceIds });
      } else {
        await ec2.send(new StopInstancesCommand({ InstanceIds: instanceIds }));
        log("INFO", "Instances stopped successfully", { instanceIds });
      }
    } else {
      log("INFO", "No matching instances found", { action, tags });
    }
  } catch (error) {
    log("ERROR", "Error managing EC2 instances", { error: error.message });
  }
};
```

**Características del Código:**
- ✅ **ESM (ES Modules)**: Usa `import/export` moderno
- ✅ **AWS SDK v3**: SDK modular (solo importa lo necesario)
- ✅ **Logging Estructurado**: JSON con `level`, `message`, `data`
- ✅ **Filtros Dinámicos**: Construye filtros basados en tags del evento
- ✅ **Manejo de errores**: Try-catch con logging de errores

---

### **3️⃣ Reglas de EventBridge**

#### **StartEC2InstancesRule** - Encender a las 9:00 AM

```yaml
StartEC2InstancesRule:
  Type: AWS::Events::Rule
  Properties:
    Name: StartEC2Instances
    ScheduleExpression: cron(0 9 * * ? *)
    State: ENABLED
    Targets:
    - Arn: !GetAtt EC2StartStopFunction.Arn
      Id: TargetLambda
      Input: '{"action": "start", "tags": {"env": "dev,test"}}'
```

#### **StopEC2InstancesRule** - Apagar a las 5:00 PM

```yaml
StopEC2InstancesRule:
  Type: AWS::Events::Rule
  Properties:
    Name: StopEC2Instances
    ScheduleExpression: cron(0 17 * * ? *)
    State: ENABLED
    Targets:
    - Arn: !GetAtt EC2StartStopFunction.Arn
      Id: TargetLambda
      Input: '{"action": "stop", "tags": {"env": "dev,test"}}'
```

**Sintaxis Cron de AWS:**

```
cron(minutos horas día_mes mes día_semana año)
      0       9      *      *      ?       *
      │       │      │      │      │       │
      │       │      │      │      │       └─ Cada año
      │       │      │      │      └─ Cualquier día de la semana
      │       │      │      └─ Cada mes
      │       │      └─ Cada día del mes
      │       └─ A las 9:00 AM (o 17:00 PM)
      └─ Minuto 0
```

> [!NOTE]
> **Zona horaria**: Las expresiones cron de EventBridge usan **UTC**. 
> Ajusta según tu zona horaria local si es necesario.

**Payload enviado a Lambda:**

| Regla | Action | Tags | Hora |
|-------|--------|------|------|
| `StartEC2Instances` | `start` | `env: "dev,test"` | 9:00 AM UTC |
| `StopEC2Instances` | `stop` | `env: "dev,test"` | 5:00 PM UTC |

---

### **4️⃣ Permisos Lambda** (`AWS::Lambda::Permission`)

```yaml
EventBridgeLambdaPermissionStart:
  Type: AWS::Lambda::Permission
  Properties:
    Action: lambda:InvokeFunction
    FunctionName: !Ref EC2StartStopFunction
    Principal: events.amazonaws.com
    SourceArn: !GetAtt StartEC2InstancesRule.Arn

EventBridgeLambdaPermissionStop:
  Type: AWS::Lambda::Permission
  Properties:
    Action: lambda:InvokeFunction
    FunctionName: !Ref EC2StartStopFunction
    Principal: events.amazonaws.com
    SourceArn: !GetAtt StopEC2InstancesRule.Arn
```

> [!IMPORTANT]
> **Resource-based Policy**: Sin estos permisos, EventBridge no podría invocar la Lambda aunque tenga la regla configurada. Es un permiso explícito que autoriza al servicio `events.amazonaws.com` a invocar la función.

---

### **5️⃣ Outputs**

```yaml
Outputs:
  LambdaFunctionArn:
    Description: Lambda Function ARN
    Value: !GetAtt EC2StartStopFunction.Arn

  StartRuleName:
    Description: EventBridge rule to start EC2 instances
    Value: !Ref StartEC2InstancesRule

  StopRuleName:
    Description: EventBridge rule to stop EC2 instances
    Value: !Ref StopEC2InstancesRule
```

Los outputs permiten:
- Referenciar recursos desde otros stacks
- Obtener ARNs para testing manual
- Documentar recursos creados

---

### **6️⃣ Configuración SAM** (`samconfig.toml`)

```toml
version = 0.1

[default.global.parameters]
stack_name = "ec2-cost-optimization"

[default.build.parameters]
cached = true       # Reutiliza builds previos si no hay cambios
parallel = true     # Build paralelo de funciones

[default.validate.parameters]
lint = true         # Validación con linting

[default.deploy.parameters]
capabilities = "CAPABILITY_IAM"    # Permite crear roles IAM
confirm_changeset = true           # Muestra cambios antes de aplicar
resolve_s3 = true                  # Crea bucket S3 automáticamente

[default.sync.parameters]
watch = true        # Hot reload en desarrollo

[default.local_start_api.parameters]
warm_containers = "EAGER"   # Pre-carga contenedores localmente

[default.local_start_lambda.parameters]
warm_containers = "EAGER"
```

## ☁️ Recursos AWS Creados

Al ejecutar `sam deploy`, se crean los siguientes recursos en tu cuenta de AWS:

| Recurso | Tipo AWS | Propósito | Costo Estimado |
|---------|----------|-----------|----------------|
| **Lambda Function** | `AWS::Lambda::Function` | Gestión de instancias EC2 | Gratis (1M invocaciones/mes) |
| **EventBridge Rule (Start)** | `AWS::Events::Rule` | Programar encendido 9 AM | Gratis (primeros 14M eventos/mes) |
| **EventBridge Rule (Stop)** | `AWS::Events::Rule` | Programar apagado 5 PM | Gratis |
| **Lambda Permissions** | `AWS::Lambda::Permission` | Autorizar EventBridge | Gratis |
| **IAM Policy** | Inline en Lambda | Permisos EC2 | Gratis |
| **CloudWatch Log Group** | Auto-creado | Logs de Lambda | $0.50/GB almacenado |

**💰 Costo Total de la Automatización**: 
- **Free Tier**: Completamente gratis
- **Post Free Tier**: < $0.10/mes (2 invocaciones/día × 30 días = 60 invocaciones)

**💰 Ahorro Potencial en EC2**:

| Parámetro | Valor |
|-----------|-------|
| Tipo de instancia | t3.medium |
| Costo por hora (us-east-1) | ~$0.0416 |
| Instancias dev/test | 3 |
| Horas laborales | 8 horas/día (9-17) |
| Días laborales | 22 días/mes |

| Escenario | Cálculo | Costo Mensual |
|-----------|---------|---------------|
| **Sin automatización** | 3 × $0.0416 × 24h × 30d | **$89.86** |
| **Con automatización** | 3 × $0.0416 × 8h × 22d | **$21.99** |
| **Ahorro** | - | **$67.87 (75%)** |

## 🔄 Flujo de Funcionamiento

### **Escenario 1: Encendido Automático (9:00 AM UTC)**

```
┌──────────────┐      Trigger         ┌───────────────────┐
│  EventBridge │    9:00 AM UTC       │                   │
│  Rule:       │ ──────────────────▶  │  EC2StartStop     │
│  Start       │                      │  Function         │
│              │  {"action":"start",  │                   │
│              │   "tags":{...}}      │                   │
└──────────────┘                      └─────────┬─────────┘
                                                │
                                                ▼
                                      ┌─────────────────────┐
                                      │  DescribeInstances  │
                                      │  Filter: tag:env =  │
                                      │  ["dev", "test"]    │
                                      └─────────┬───────────┘
                                                │
                                                ▼
                                      ┌─────────────────────┐
                                      │  StartInstances     │
                                      │  [i-abc, i-def,     │
                                      │   i-ghi]            │
                                      └─────────┬───────────┘
                                                │
                    ┌───────────────────────────┼───────────────────────────┐
                    │                           │                           │
                    ▼                           ▼                           ▼
           ┌─────────────┐            ┌─────────────┐            ┌─────────────┐
           │ EC2: dev-1  │            │ EC2: dev-2  │            │ EC2: test-1 │
           │ Starting... │            │ Starting... │            │ Starting... │
           │    ⬆️ ON    │            │    ⬆️ ON    │            │    ⬆️ ON    │
           └─────────────┘            └─────────────┘            └─────────────┘
```

---

### **Escenario 2: Apagado Automático (5:00 PM UTC)**

```
┌──────────────┐      Trigger         ┌───────────────────┐
│  EventBridge │    5:00 PM UTC       │                   │
│  Rule:       │ ──────────────────▶  │  EC2StartStop     │
│  Stop        │                      │  Function         │
│              │  {"action":"stop",   │                   │
│              │   "tags":{...}}      │                   │
└──────────────┘                      └─────────┬─────────┘
                                                │
                                                ▼
                                      ┌─────────────────────┐
                                      │  DescribeInstances  │
                                      │  Filter: tag:env =  │
                                      │  ["dev", "test"]    │
                                      └─────────┬───────────┘
                                                │
                                                ▼
                                      ┌─────────────────────┐
                                      │  StopInstances      │
                                      │  [i-abc, i-def,     │
                                      │   i-ghi]            │
                                      └─────────┬───────────┘
                                                │
                    ┌───────────────────────────┼───────────────────────────┐
                    │                           │                           │
                    ▼                           ▼                           ▼
           ┌─────────────┐            ┌─────────────┐            ┌─────────────┐
           │ EC2: dev-1  │            │ EC2: dev-2  │            │ EC2: test-1 │
           │ Stopping... │            │ Stopping... │            │ Stopping... │
           │    ⬇️ OFF   │            │    ⬇️ OFF   │            │    ⬇️ OFF   │
           └─────────────┘            └─────────────┘            └─────────────┘
```

---

### **Instancias de Producción (No Afectadas)**

```
                    ┌─────────────────────────────────────────┐
                    │                                         │
                    │   EC2: prod-server                      │
                    │   tag: env=prod                         │
                    │                                         │
                    │   ✅ SIEMPRE RUNNING (24/7)             │
                    │                                         │
                    │   No coincide con filtro:               │
                    │   tag:env = ["dev", "test"]             │
                    │                                         │
                    └─────────────────────────────────────────┘
```

## 🚀 Comandos Útiles

### **Instalación Inicial**

```bash
# Verificar que SAM CLI esté instalado
sam --version

# Verificar que AWS CLI esté configurado
aws sts get-caller-identity

# Instalar dependencias de la función Lambda
cd ec2-automation
npm install
cd ..
```

### **Validación de Template**

```bash
# Validar sintaxis de template.yaml
sam validate

# Validar con linting estricto
sam validate --lint
```

### **Build & Deploy**

```bash
# Construir la aplicación (genera .aws-sam/build/)
sam build

# Primera vez: deployment guiado
sam deploy --guided

# Deployments subsiguientes (usa samconfig.toml)
sam build && sam deploy

# Deployment sin confirmación (CI/CD)
sam build && sam deploy --no-confirm-changeset
```

**Durante `sam deploy --guided`:**
```
Stack Name [sam-app]: ec2-cost-optimization
AWS Region [us-east-1]: us-east-1
Confirm changes before deploy [y/N]: y
Allow SAM CLI IAM role creation [Y/n]: Y
Save arguments to samconfig.toml [Y/n]: Y
```

### **Testing Manual de la Lambda**

#### **1. Probar desde la consola AWS**

1. Ir a AWS Lambda Console → `EC2StartStopFunction`
2. Click en **Test** → Crear evento de prueba
3. Usar el siguiente JSON:

**Evento para DETENER instancias:**
```json
{
  "action": "stop",
  "tags": {
    "env": "dev,test"
  }
}
```

**Evento para INICIAR instancias:**
```json
{
  "action": "start",
  "tags": {
    "env": "dev,test"
  }
}
```

4. Click en **Test** y verificar resultado

#### **2. Probar desde AWS CLI**

**Bash:**
```bash
# Invocar Lambda para detener instancias
aws lambda invoke \
  --function-name EC2StartStopFunction \
  --payload '{"action": "stop", "tags": {"env": "dev,test"}}' \
  --cli-binary-format raw-in-base64-out \
  response.json

cat response.json
```

**PowerShell:**
```powershell
# Invocar Lambda para detener instancias
aws lambda invoke `
  --function-name EC2StartStopFunction `
  --payload '{"action": "stop", "tags": {"env": "dev,test"}}' `
  --cli-binary-format raw-in-base64-out `
  response.json

Get-Content response.json
```

### **Monitorear Logs**

```bash
# Seguir logs de Lambda en tiempo real
aws logs tail /aws/lambda/EC2StartStopFunction --follow

# Ver logs de los últimos 10 minutos
aws logs tail /aws/lambda/EC2StartStopFunction --since 10m

# Con SAM CLI
sam logs -n EC2StartStopFunction --stack-name ec2-cost-optimization --tail
```

### **Modificar Horarios para Testing**

Para probar la automatización sin esperar al horario programado, puedes modificar las reglas temporalmente:

**Bash:**
```bash
# Obtener hora actual UTC
export CURRENT_MINUTE=$(date -u +"%M")
export CURRENT_HOUR=$(date -u +"%H")
export STOP_MINUTE=$(( (CURRENT_MINUTE + 5) % 60 ))
export START_MINUTE=$(( (CURRENT_MINUTE + 10) % 60 ))

echo "Hora actual (UTC): $CURRENT_HOUR:$CURRENT_MINUTE"
echo "Deteniendo instancias a las: $CURRENT_HOUR:$STOP_MINUTE"
echo "Iniciando instancias a las: $CURRENT_HOUR:$START_MINUTE"

# Actualizar regla de Stop para ejecutar en 5 minutos
aws events put-rule \
  --name StopEC2Instances \
  --schedule-expression "cron($STOP_MINUTE $CURRENT_HOUR * * ? *)"

# Actualizar regla de Start para ejecutar en 10 minutos
aws events put-rule \
  --name StartEC2Instances \
  --schedule-expression "cron($START_MINUTE $CURRENT_HOUR * * ? *)"

# Verificar configuración
aws events list-rules --name-prefix St
```

**PowerShell:**
```powershell
# Obtener hora actual UTC
$currentTime = [DateTime]::UtcNow
$stopMinute = ($currentTime.Minute + 5) % 60
$startMinute = ($currentTime.Minute + 10) % 60
$hour = $currentTime.Hour

Write-Output "Hora actual (UTC): $($currentTime.ToString('HH:mm'))"
Write-Output "Deteniendo instancias a las: ${hour}:${stopMinute}"
Write-Output "Iniciando instancias a las: ${hour}:${startMinute}"

# Actualizar reglas
aws events put-rule --name StopEC2Instances --schedule-expression "cron($stopMinute $hour * * ? *)"
aws events put-rule --name StartEC2Instances --schedule-expression "cron($startMinute $hour * * ? *)"
```

### **CloudWatch Logs Insights**

```sql
-- Ver todos los logs de la función
fields @timestamp, level, message, @message
| sort @timestamp desc
| limit 100

-- Filtrar solo operaciones de start
fields @timestamp, message, instanceIds
| filter message like /started/
| sort @timestamp desc

-- Filtrar solo operaciones de stop
fields @timestamp, message, instanceIds
| filter message like /stopped/
| sort @timestamp desc

-- Contar operaciones por tipo
fields message
| filter level = "INFO"
| stats count() by message
```

### **Cleanup (Eliminar Stack)**

```bash
# Eliminar todos los recursos creados por SAM
sam delete --stack-name ec2-cost-optimization

# O simplemente (usa samconfig.toml)
sam delete

# Sin confirmación (CI/CD)
sam delete --no-prompts
```

> [!WARNING]
> **Importante**: Después de eliminar el stack de automatización, asegúrate de también eliminar el stack de infraestructura del laboratorio:
> ```bash
> # Desde CloudFormation Console o CLI
> aws cloudformation delete-stack --stack-name lab-stack-10-9
> ```

## 💡 Ventajas del Proyecto

| Ventaja | Descripción |
|---------|-------------|
| **💰 Ahorro de Costos** | Reduce hasta 75% el costo de instancias dev/test |
| **🤖 Automatización Total** | Sin intervención manual diaria |
| **🏷️ Flexibilidad con Tags** | Fácil agregar/quitar instancias cambiando tags |
| **🛡️ Protección de Producción** | Instancias `env=prod` nunca son afectadas |
| **📊 Observabilidad** | Logs estructurados JSON para debugging |
| **📝 Infrastructure as Code** | Infraestructura reproducible y versionable |
| **⚡ Serverless** | Sin servidores que gestionar |
| **🔒 Seguridad** | IAM con permisos mínimos |
| **🌐 Escalable** | Funciona con cualquier cantidad de instancias |
| **🔧 Extensible** | Fácil agregar más tags o lógica |

## 📚 Casos de Uso

Este patrón arquitectónico es ideal para:

| Caso de Uso | Descripción | Beneficio |
|-------------|-------------|-----------|
| **Ambientes Dev/Test** | Apagar fuera de horario laboral | 💰 Ahorro 66-75% |
| **Ambientes de Staging** | Solo activos durante releases | 💰 Ahorro variable |
| **Laboratorios de Capacitación** | Activos solo durante cursos | 💰 Ahorro significativo |
| **Demos para Clientes** | Encender bajo demanda | ⚡ Flexibilidad |
| **Procesamiento Batch** | Encender para jobs nocturnos | 🔄 Automatización |
| **DR/Backup Sites** | Encender solo para pruebas | 🛡️ Costo optimizado |

## 🧠 Conceptos Clave Aprendidos

### **1. Event-Driven Architecture**

La arquitectura basada en eventos permite:
- **Desacoplamiento**: EventBridge y Lambda son independientes
- **Escalabilidad**: Lambda escala automáticamente
- **Costo efectivo**: Solo pagas por ejecución

### **2. Infrastructure as Code (IaC)**

Con AWS SAM:
- **Reproducible**: Mismo resultado cada vez
- **Versionable**: Control de cambios con Git
- **Auditable**: Historial de modificaciones
- **Colaborativo**: Equipo puede revisar cambios

### **3. Tagging Strategy**

Los tags en AWS permiten:
- **Organización**: Clasificar recursos por ambiente
- **Automatización**: Acciones basadas en tags
- **Billing**: Reportes de costos por tag
- **Seguridad**: Políticas basadas en tags

### **4. Least Privilege Principle**

La función Lambda solo tiene:
- `ec2:DescribeInstances` - Solo lectura
- `ec2:StartInstances` - Solo start
- `ec2:StopInstances` - Solo stop

**No tiene**:
- ❌ `ec2:TerminateInstances`
- ❌ `ec2:CreateInstance`
- ❌ Acceso a otros servicios

### **5. Cron Expressions en AWS**

Formato: `cron(minutos horas día_mes mes día_semana año)`

| Expresión | Significado |
|-----------|-------------|
| `cron(0 9 * * ? *)` | 9:00 AM UTC diario |
| `cron(0 17 * * ? *)` | 5:00 PM UTC diario |
| `cron(0 9 ? * MON-FRI *)` | 9 AM solo días laborales |
| `cron(0 0 1 * ? *)` | Primer día de cada mes |

## ⚠️ Troubleshooting

### **Problema: Las instancias no se inician/detienen**

**Causa 1**: Tags incorrectos en las instancias.

**Verificación**:
```bash
# Listar instancias con tag env=dev o env=test
aws ec2 describe-instances \
  --filters "Name=tag:env,Values=dev,test" \
  --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name,Env:Tags[?Key=='env'].Value|[0]}"
```

**Solución**: Asegúrate de que las instancias tengan el tag `env` con valor `dev` o `test`.

---

### **Problema: Lambda no tiene permisos**

**Causa**: Policy IAM incorrecta.

**Verificación**:
```bash
# Ver política de la función
aws lambda get-function-configuration --function-name EC2StartStopFunction
```

**Solución**: Re-desplegar con `sam build && sam deploy`.

---

### **Problema: EventBridge no invoca Lambda**

**Causa**: Permisos de invocación faltantes.

**Verificación**:
```bash
# Ver política basada en recursos de Lambda
aws lambda get-policy --function-name EC2StartStopFunction
```

**Solución**: Verificar que existan los recursos `EventBridgeLambdaPermissionStart` y `EventBridgeLambdaPermissionStop` en el template.

---

### **Problema: Horario incorrecto**

**Causa**: Expresiones cron en UTC, no en hora local.

**Solución**: Calcular la diferencia horaria y ajustar el cron.

| Tu zona horaria | Hora deseada | Cron (UTC) |
|-----------------|--------------|------------|
| UTC-5 (EST) | 9 AM local | `cron(0 14 * * ? *)` |
| UTC-3 (Argentina) | 9 AM local | `cron(0 12 * * ? *)` |
| UTC+1 (España) | 9 AM local | `cron(0 8 * * ? *)` |

---

### **Problema: `sam build` falla**

**Causa**: Node.js no instalado o versión incorrecta.

**Solución**:
```bash
# Verificar Node.js
node --version  # Debe ser 18.x o superior

# Instalar dependencias
cd ec2-automation && npm install && cd ..

# Rebuild
sam build
```

## 📋 Checklist de Deployment

**Antes de `sam deploy --guided`:**
- [ ] AWS CLI configurado (`aws configure`)
- [ ] SAM CLI instalado (`sam --version >= 1.100.0`)
- [ ] Región AWS decidida (ej: `us-east-1`)
- [ ] Instancias EC2 con tags correctos (`env=dev`, `env=test`, `env=prod`)
- [ ] Template validado (`sam validate`)

**Después del deployment:**
- [ ] Stack creado exitosamente en CloudFormation
- [ ] Función Lambda visible en consola
- [ ] Reglas EventBridge creadas (`StartEC2Instances`, `StopEC2Instances`)
- [ ] Test manual de Lambda (stop → start)
- [ ] Verificar instancias cambian de estado
- [ ] Logs visibles en CloudWatch

**Para testing rápido:**
- [ ] Modificar reglas para ejecutar en minutos
- [ ] Observar logs en tiempo real
- [ ] Verificar cambio de estado en EC2 Console

## 📖 Recursos Adicionales

### **Documentación Oficial**
- [AWS SAM Documentation](https://docs.aws.amazon.com/serverless-application-model/)
- [Amazon EventBridge Scheduled Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/)
- [Amazon EC2 API Reference](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/)
- [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/)

### **Tutoriales y Workshops**
- [AWS SAM Workshop](https://catalog.workshops.aws/complete-aws-sam/)
- [Serverless Patterns Collection](https://serverlessland.com/patterns)
- [AWS Cost Optimization Hub](https://aws.amazon.com/aws-cost-management/cost-optimization/)

### **Best Practices**
- [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/)
- [EC2 Instance Scheduler](https://aws.amazon.com/solutions/implementations/instance-scheduler-on-aws/)
- [Tagging Best Practices](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html)

## 🛠️ Próximos Pasos Sugeridos

### **Nivel Básico**
- [ ] Agregar más ambientes (ej: `staging`, `qa`)
- [ ] Ajustar horarios a tu zona horaria
- [ ] Agregar notificación SNS cuando se ejecuta

### **Nivel Intermedio**
- [ ] Implementar horarios diferentes para días laborales vs fines de semana
- [ ] Agregar CloudWatch Alarms para errores
- [ ] Crear dashboard de CloudWatch con métricas

### **Nivel Avanzado**
- [ ] Implementar Instance Scheduler completo (múltiples schedules)
- [ ] Agregar API Gateway para control manual
- [ ] Integrar con Slack/Teams para notificaciones
- [ ] Implementar schedules por proyecto/equipo

## 📋 Resumen del Lab

Este laboratorio cubre de forma práctica:

### **🏗️ Infraestructura**
- **AWS SAM**: Creación y despliegue con IaC
- **CloudFormation**: Gestión automatizada de recursos
- **IAM**: Configuración de permisos mínimos

### **🔄 Integración de Servicios**
- **Amazon EventBridge**: Programación con cron expressions
- **AWS Lambda**: Función serverless para gestión EC2
- **Amazon EC2**: Control de ciclo de vida de instancias

### **📊 Observabilidad**
- **CloudWatch Logs**: Logging estructurado JSON
- **AWS X-Ray**: Trazabilidad distribuida

### **💰 Optimización de Costos**
- **Automatización**: Reducción de intervención manual
- **Scheduling**: Recursos solo cuando se necesitan
- **Tagging**: Estrategia para clasificar recursos

---

## 🤝 Contribuciones

Este es un proyecto educativo. Si encuentras mejoras:

1. Fork el proyecto
2. Crea una rama para tu feature
3. Commit tus cambios
4. Push a la rama
5. Abre un Pull Request

---

## 📝 Licencia

Este proyecto es de código abierto y está disponible para fines educativos.

---

## 👤 Autor

Proyecto de laboratorio para aprender automatización de costos en AWS.

---

**⭐ Si este laboratorio te resultó útil para aprender optimización de costos en AWS, considera darle una estrella!**

**¡Feliz aprendizaje! 🚀**
