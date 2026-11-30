# Arction MVP modeling language

`schema/model.schema.json` is the JSON Schema Draft 2020-12 contract for the `ee-arch/v1` YAML DSL. Validate each document in a UTF-8 YAML stream against this schema. Separate multiple resources with `---`. Every resource declares `apiVersion`, `kind`, `metadata` and `spec`.

```yaml
apiVersion: ee-arch/v1
kind: DataType
metadata:
  id: shared.uint8
  owner: shared
spec:
  base: uint8
```

Every ID has at least two dot-delimited segments. A segment begins with a lower-case letter and can contain lower-case letters, digits and hyphens. The first segment and `metadata.owner` must match the namespace in the vehicle manifest. IDs are unique across the integrated model, independent of kind or source path. Each reference contains the full target ID. Its field determines the expected target kind.

## Supported resources

| Kind | Properties | Meaning |
| --- | --- | --- |
| `DataType` | `base` | `boolean`, `uint8` or `uint16`. Base types represent a Boolean or an unsigned integer with the named bit width. |
| `Requirement` | `text` | System requirement text. |
| `ECU` | `cpuCapacityPercent`, `memoryCapacityMiB`, `connections` | Positive CPU and memory capacities declared for this target. Each connection has a `networkRef` to a Network and, when applicable, an `ipAddress`. |
| `Network` | `protocol`, optional `vlanId` | An `ETHERNET` or `CAN` segment. A VLAN ID describes Ethernet segmentation. |
| `Component` | `provides`, `requires` | Lists of provided ServiceInterface IDs and consumed contracts. Each consumed contract has a `serviceRef` to a ServiceInterface and a minimum `version`. |
| `ServiceInterface` | `version`, `events`, `satisfies` | A versioned event contract that traces to Requirement IDs. Each event has a `name` and a `typeRef` to a DataType. |
| `Deployment` | `componentRef`, `ecuRef`, `cpuBudgetPercent`, `memoryBudgetMiB` | Allocation of a Component to an ECU. Budgets use the same units as the target's capacities. |
| `CommunicationBinding` | `serviceRef`, `networkRef`, `serviceId` | SOME/IP binding of a ServiceInterface to an Ethernet Network. |
| `Frame` | `networkRef`, `canId`, `dlc`, `transmitterRef`, `receiverRefs` | A classic CAN frame on a Network with an 11-bit identifier, a payload length in bytes and sending and receiving ECU IDs. |
| `Signal` | `frameRef`, `typeRef`, `startBit`, `bitLength` | A DataType value packed into a Frame as unsigned little-endian data. Bit positions start at zero and the signal inherits the frame's receiving ECUs. |

The resource schema defines the required keys, value shapes and supported properties. The toolchain checks expected reference types, ownership, provider compatibility, network scopes, signal layouts, deployments, resource budgets and requirement coverage against the linked model. Contract versions use three numeric components without pre-release or build suffixes. A provider satisfies a consumer's minimum version when the major versions match and the provider's version is greater than or equal to the requested version.

`models/model.yaml` supplies `shared.boolean`, `shared.uint8` and `shared.uint16`. The vehicle lock selects the schema and shared types together by an exact package tag, such as `v1.0.0`. The sibling vehicle repository contains the integration commands for validation, generation and candidate review.

See the [model scope and identity decisions](docs/decisions/0001-mvp-model-scope.md), the [locked integration decision](docs/decisions/0002-locked-integration.md) and the [vehicle integration commands](../ee-arch-vehicel-model1/README.md).
