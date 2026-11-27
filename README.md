# ArmoniK Central — GitOps

**A Kubernetes-native platform prototype for centralized ArmoniK infrastructure provisioning, deployment and lifecycle management.**

Built around Backstage, Crossplane, Argo CD and a custom Kubernetes operator, ArmoniK Central explores how complex distributed computing environments can be delivered through a unified, governed, self-service platform.

> [!IMPORTANT]
> **Public demonstration repository — not the operational GitOps repository.**
>
> This repository is an independent, sanitized snapshot of the private GitOps repository used by the functional ArmoniK Central prototype. It preserves the desired-state manifests of the November 26, 2026 demonstration, with sensitive infrastructure identifiers replaced by illustrative values.
>
> It is published for architectural and technical evaluation. Some required components and container images are not publicly distributed. This repository is neither a standalone installation package nor a production-ready distribution. Do not apply these manifests to a live cluster without reviewing and adapting them.

## 1. Vision

ArmoniK Central provides a central entry point for requesting, deploying, observing and managing ArmoniK environments across customers and infrastructure targets.

The objective is to separate the consumption of distributed computing resources from the complexity of their underlying infrastructure, while retaining visibility and control for platform and operations teams.

![ArmoniK Central — Product vision](images/ArmoniK-Central-overview.png)

*Product vision: centralized management of customer-owned or service-provider-managed environments. The illustration includes prospective capabilities and infrastructure targets beyond the implemented prototype. The Anéo hosting model is illustrative, not a statement of an existing production service or commercial agreement.*

The prototype currently implements local Kubernetes and AWS/EKS targets. Azure, GCP, additional connectivity models and production-grade compliance capabilities shown in the vision are possible directions, not demonstrated implementations.

## 2. Platform capabilities

| Area | Prototype capabilities |
| --- | --- |
| Developer experience | Backstage self-service templates, catalog, environment and deployment views |
| Identity and governance | Keycloak authentication, OpenFGA authorization, customer and tenant management |
| GitOps | Declarative requests, Git pull requests, Argo CD reconciliation and pruning |
| Infrastructure | Crossplane compositions for local Kubernetes and AWS/EKS |
| Cloud access | Dynamic generation and selection of AWS ClusterProviderConfigs |
| ArmoniK deployment | Helm-based realization, release catalog and compute-plane selection |
| Service ownership | Embedded and Platform service-sharing modes, coordinated ownership transitions |
| Runtime observation | Infrastructure and runtime requirements, observations and platform service bindings |
| Service consumption | ArmoniK as a Service request flow, compute profiles, lifetime and terms declarations |
| Usage | Prototype usage and billing views, including environment lifecycle and node configuration |

These capabilities belong to the overall prototype; this repository exposes its GitOps layer, not the complete implementation of every component. Compute-profile and lifetime declarations are part of the service contract and should not be interpreted as evidence of support for every accelerator type or guaranteed automatic expiration. Usage tracking is not a production invoicing system.

## 3. Technical architecture

![ArmoniK Central — Technical architecture and IDP Controller](images/Armonik-Central-architecture.png)

The architecture separates the user experience, desired state, infrastructure reconciliation and runtime observation.

| Component | Responsibility |
| --- | --- |
| Backstage | Self-service requests, catalog and platform visibility |
| Keycloak / OpenFGA | Authentication and authorization |
| Git | Versioned desired state and catalog metadata |
| Argo CD | Synchronization of declarative resources into the management cluster |
| Crossplane | Infrastructure and deployment composition and reconciliation |
| KCL and custom Composition Functions | Translation of platform APIs into composed resources |
| IDP Controller | Runtime discovery, observations, service bindings and ownership coordination |
| Helm | Realization of ArmoniK releases on target Kubernetes clusters |

The management plane and execution environments are logically separated. The same developer-facing platform API can target local Kubernetes or provisioned AWS infrastructure.

## 4. Declarative infrastructure provisioning

The `ArmoniKEnvironment` API abstracts the infrastructure required to host ArmoniK deployments. Backstage generates the desired state in Git rather than provisioning resources directly.

Crossplane selects the appropriate Composition using a label selector:

```yaml
spec:
  crossplane:
    compositionSelector:
      matchLabels:
        platform.ronald.dev/provider: aws
  provider: aws
```

The selector identifies the appropriate Composition; the `provider` field expresses the platform-level infrastructure choice.

```mermaid
flowchart TD
    XR[ArmoniKEnvironment] --> S{Composition selector}
    S -->|local| L[Local Kubernetes Composition]
    S -->|aws| A[AWS Composition]
    L --> K[Local Kubernetes environment]
    A --> N[VPC, networking and IAM]
    A --> E[EKS cluster and node groups]
    N --> E
```

See the [environment API](environments/local/platform/core/xrd-armonik-environment.yaml), [local Composition](environments/local/platform/core/composition-armonik-environment.yaml) and [AWS Composition](environments/local/platform/core/composition-armonik-environment-aws.yaml).

## 5. Dynamic cloud access

A key architectural decision is to decouple infrastructure composition from the target AWS account and its authentication configuration.

Instead of hard-coding a provider configuration into the environment Composition, the platform introduces a `CloudAccess` abstraction. Nested Crossplane Compositions generate the provider-specific resources and the corresponding `ClusterProviderConfig`.

```mermaid
flowchart TD
    E[ArmoniKEnvironment] -->|cloudAccessRef| C[CloudAccess]
    C -->|cloud-access Composition| A[AWSCloudAccess]
    F[AWSCloudAccessConfig] -.->|Credential reference and IAM role| A
    A -->|aws-cloud-access Composition| P[ClusterProviderConfig]
    E --> R[AWS Managed Resources]
    R -->|providerConfigRef| P
    F -.-> S[Kubernetes Secret reference]
```

The environment Composition resolves the generated provider configuration through the composed resource references of `AWSCloudAccess`, then injects the corresponding `providerConfigRef` into AWS Managed Resources.

This design allows the same AWS environment Composition to be reused with different cloud-access configurations, without embedding account-specific credentials in the Composition itself.

Relevant manifests:

- [CloudAccess XRD](environments/local/platform/core/xrd-cloud-access.yaml)
- [CloudAccess Composition](environments/local/platform/core/composition-cloud-access.yaml)
- [AWSCloudAccess XRD](environments/local/platform/core/xrd-aws-cloud-access.yaml)
- [AWSCloudAccess Composition](environments/local/platform/core/composition-aws-cloud-access.yaml)
- [Example AWS access configuration](environments/local/platform/core/AWSCloudConfig.yaml)

The demonstration uses two logical CloudAccess objects backed by the same example AWS configuration. This illustrates the abstraction without claiming that separate AWS accounts were used in the demonstration.

## 6. Multi-tenancy and authorization

The platform model distinguishes customers, tenants, users and cloud-access configurations. This separates the organization consuming a service from the infrastructure hosting that service.

Keycloak provides identity authentication, OpenFGA provides relationship-based authorization, and a user registry maintains customer associations and onboarding state. Backstage uses this context to expose appropriate actions and enforce authorization through backend checks.

In the ArmoniK as a Service scenario, an authorized customer administrator can request an environment without having to select the underlying AWS account or cloud credentials.

The [OpenFGA authorization model](environments/local/platform/authorization/openfga/authorization-model.fga) is included in this repository. The identity infrastructure, registry implementation and complete authorization integration are outside the scope of this snapshot.

This is a prototype governance model, not a certification of tenant isolation, regulatory compliance or production security.

## 7. ArmoniK as a Service

ArmoniK Central explores two complementary consumption models: customer-controlled infrastructure and service-provider-managed computing environments.

In the service model, the customer expresses a need for computing capacity while the platform resolves the hosting tenant, cloud access and underlying infrastructure.

### Demonstration scenario — November 26, 2026

A fictional university administrator, Marie Dupont, requests an ArmoniK environment on behalf of Université X. The scenario illustrates a managed hosting model using AWS in the Paris region.

The request includes:

- a compute profile (`gpu` in the demonstration manifest);
- a disposable lifecycle with a requested lifetime of 30 days;
- acceptance of demonstration service terms;
- a managed hosting configuration resolved through `CloudAccess`.

A separate `ArmoniKDeployment` declares the ArmoniK release, platform service-sharing choices and compute-plane profiles.

```mermaid
flowchart TD
    U[Customer administrator] --> B[Backstage self-service request]
    B --> G[Git desired state]
    G --> AR[Argo CD]
    AR --> E[ArmoniKEnvironment]
    E --> I[AWS infrastructure and EKS]
    AR --> D[ArmoniKDeployment]
    D -->|environmentRef| E
    D --> H[Helm realization on target environment]
```

The demonstration manifests are preserved here even after the original execution environment is removed:

| Artifact | Link |
| --- | --- |
| Environment | [armonik-environment.yaml](environments/local/armonik/environments/demo-aneo-2611/armonik-environment.yaml) |
| Deployment | [armonik-deployment.yaml](environments/local/armonik/deployments/demo-aneo-2611-armonik/armonik-deployment.yaml) |
| Environment catalog entity | [catalog-info.yaml](catalog/armonik/environments/demo-aneo-2611/catalog-info.yaml) |
| Deployment catalog entity | [catalog-info.yaml](catalog/armonik/deployments/demo-aneo-2611-armonik/catalog-info.yaml) |
| Release definition | [ArmoniK 0.1.10](environments/local/platform/releases/armonik-0-1-10.yaml) |

The snapshot captures desired state, not live infrastructure, runtime status or customer data.

## 8. Platform service ownership and deployment lifecycle

Multiple ArmoniK deployments can coexist within the same environment. Supporting services must therefore have an ownership lifecycle that is not necessarily tied to a single Helm release.

The platform distinguishes two sharing modes:

- **Embedded:** a service is associated with a specific ArmoniK deployment.
- **Platform:** a service is managed at the platform level and can be shared where appropriate.

The prototype implements a coordinated, two-phase promotion mechanism for supported embedded operators. The IDP Controller records and arbitrates the transition, the deployment Composition Function drives Helm values, and the ArmoniK Helm chart retains the relevant persistent operator resources before detaching them from the original release.

The objective is to allow a deployment to be removed without disrupting another deployment that relies on shared platform services.

See the [deployment API](environments/local/platform/core/xrd-armonik-deployment.yaml), [deployment Composition](environments/local/platform/core/composition-armonik-deployment.yaml) and [PlatformServiceBindings CRD](environments/local/platform/core/crd-platform-service-bindings.yaml).

## 9. Runtime observation and the IDP Controller

Successful resource creation does not necessarily mean that an ArmoniK environment is operational. The platform therefore distinguishes declared requirements from observed runtime state.

The custom IDP Controller observes local and remote Kubernetes environments, discovers platform services, updates inventories and coordinates service bindings. Crossplane remains responsible for composition and infrastructure reconciliation.

The observation model includes:

- `InfrastructureRequirements` and `InfrastructureObservation`;
- `RuntimeRequirements` and `RuntimeObservation`;
- `PlatformServiceBindings`;
- `ManagementPlane`.

For example, the [ArmoniK runtime requirements](environments/local/platform/core/runtime-requirements-armonik.yaml) declaratively identify expected compute deployments, control-plane components, services, ingresses, storage resources, configuration Secrets and KEDA scaling objects.

These requirements describe what to observe, not the sensitive contents of the observed resources.

The controller implementation is not included in this GitOps repository.

## 10. GitOps lifecycle

Git is the desired-state boundary of the platform. Backstage does not directly deploy ArmoniK: it writes declarative resources and catalog metadata to Git, and Argo CD reconciles the management cluster from that state.

```mermaid
flowchart LR
    B[Backstage] --> P[Pull request]
    P --> G[Git desired state]
    G --> A[Argo CD]
    A --> X[Crossplane]
    X --> T[Infrastructure and Helm releases]
    T --> O[Runtime observation]
    O --> B
```

Creation and deletion update both the desired-state manifests and their corresponding Backstage catalog entities.

The reverse lifecycle follows the same contract: removing deployment and environment manifests from Git allows Argo CD to prune the corresponding resources and Crossplane to reconcile deletion of their composed resources. Platform-owned services have their own ownership lifecycle.

AWS cleanup checks were performed during prototype testing to identify residual infrastructure after deletion. Production use would require further validation, safeguards and operational procedures.

## 11. Usage and billing

The prototype includes usage and billing views designed to make environment consumption visible, including creation and deletion dates, elapsed lifetime, node count and node type.

The objective is to establish a basis for resource accountability and future cost allocation across customers and tenants. Actual cloud-cost reconciliation, pricing, invoicing and financial controls are outside the demonstrated scope.

## 12. Repository layout

```text
.
├── README.md
├── images/                        # Product vision and technical architecture
├── bootstrap/                     # Root Argo CD Application
├── bootstrap-manual/              # Manual GitOps synchronization example
├── catalog/                       # Backstage catalog metadata
│   ├── armonik/
│   │   ├── deployments/
│   │   └── environments/
│   └── workloads/
└── environments/
    └── local/                     # Management-plane GitOps configuration
        ├── applications/          # Argo CD Applications and projects
        ├── armonik/               # Environment and deployment desired state
        ├── platform/
        │   ├── authorization/     # OpenFGA model
        │   ├── core/              # XRDs, CRDs, Compositions, Functions, RBAC
        │   ├── portal/
        │   └── releases/          # ArmoniK release definitions
        └── workloads/             # Example workload declarations
```

The `environments/local` path refers to the demonstration management-plane configuration, which can provision remote AWS execution environments as well as local Kubernetes resources.

## 13. Publication scope and limitations

This public repository is intentionally distinct from the private operational GitOps repository. It has an independent Git history and sanitized infrastructure and identity identifiers.

The broader platform also includes the following components, whose implementations are not distributed as part of this snapshot:

| Component | Role |
| --- | --- |
| `idp-portal` | Backstage user experience and backend integration |
| `idp-controller` | Runtime observation, service ownership and coordination |
| `function-armonik-environment` | Environment composition logic and aggregation |
| `function-armonik-deployment` | Deployment composition logic and Helm realization |
| `armonik-helm-chart` | ArmoniK Helm realization and service ownership integration |
| `provider-helm-eks-helper` | Runtime helper for EKS authentication |

References to these components are retained where useful to understanding the architecture. Their presence in the manifests does not imply public availability or permission to redistribute their implementations.

AWS credentials, Kubernetes Secrets, identity infrastructure and operational configuration must be supplied independently. The published manifests should be read as architectural examples rather than deployment instructions.

This is a functional prototype, not an official ArmoniK distribution or a production-ready platform. Further work would be required for production hardening, resilience, security assurance and integration into a customer's information system.


## 14. Author and contact

**Ronald Le Pape — Platform Engineering / DevOps**

Design and implementation of the ArmoniK Central platform prototype.

I am available to discuss the architecture, evaluate use cases and collaborate on adapting and implementing this approach within enterprise environments, including integration with existing infrastructure, identity systems, governance and operational requirements.

Contact: [GitHub — RonaldLePape](https://github.com/RonaldLePape).

---

ArmoniK and the other technologies referenced in this repository belong to their respective projects and rights holders. References to third-party products and organizations are provided for technical and illustrative purposes and do not imply endorsement.

## Copyright and usage

Copyright © 2026 Ronald Le Pape. All rights reserved.

This repository is publicly accessible for architectural
review, technical evaluation and demonstration purposes.

No license is granted to reproduce, modify, redistribute
or commercially exploit the author's original work without
prior written permission.

Third-party components remain subject to their respective
licenses and terms of use.
