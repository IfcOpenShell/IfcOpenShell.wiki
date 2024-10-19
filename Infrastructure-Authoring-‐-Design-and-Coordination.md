# Purpose

This page is intended to collect design decisions and provide a high-level overview to development tasks related to authoring in the infrastructure domain with IfcOpenShell and bonsai.

## Background

See [original discussion](https://community.osarch.org/messages/219#Message_1574) at OSArch.

## Separation of Concerns

A primary goal of these infrastructure authoring capabilities will be to accommodate two user personas:
1. Typical user interacting with the Blender GUI to create and edit infrastructure elements.
2. Computational designer interacting programmatically via text-based coding or visual programming (e.g. sverchok)

Accordingly, the goal of these infra additions will be to target the existing ifcopenshell.api namespace.

## Preliminary UI concept

![db2r6o6srwbv](https://github.com/user-attachments/assets/76bb9246-1069-4e74-951a-9a46a179a751)

| UI Element | Corresponding IFC Class(es) | Namespace | Notes |
|--|--|--|--|
| Points | IfcAnnotation | tbd | PredefinedType.SURVEY for existing points.  Potentially user-defined type .COGO. (coordinate geometry )for design points|
| Terrain | IfcGeotechnicalAssembly | api.geometry (?) ||
| Alignment | IfcAlignment / IfcAlignmentHorizontal | api.gemetry ||
| Profile | IfcAlignmentVertical | api.geometry ||
| Corridor | IfcRoad | tbd ||
| Typical Section | IfcRoadPart | api.profile | aka in industry as template component or subassembly|
| Cross Sections | ? | api.drawing ||


