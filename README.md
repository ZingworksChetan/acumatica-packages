# acumatica-packages
This repository contains shared dependencies and utilities required for building and deploying following Acumatica Customization Projects via a CI/CD pipeline.

  - [`acumatica-uss-fence-customizations`](https://github.com/USSBI/acumatica-uss-fence-customizations)
  - [`accu-united-site-services`](https://github.com/USSBI/accu-united-site-services)

---
## Purpose

This repository serves as a **shared dependency layer** for multiple Acumatica customization projects. Both `acumatica-uss-fence-customizations` and `accu-united-site-services` projects reference this repository in their CI/CD pipelines:

1. Access required DLLs during the build phase.
2. Use `CustomizationPackageTools` to:
   - Parse the `_project/` folder XML definitions.
   - Generate the final `project.xml`.
   - Package the customization into a deployable `.zip`.

---
## CustomizationPackageTool

This tool is a utility required to **build deployable customization ZIPs** from source files.
- Parses all XML files in `_project/`.
- Generates a combined `project.xml` file.
- Packages the following folders into a `.zip` file:
  - `/Bin`
  - `/Pages`
  - `/_project`
 
 ### Usage of CustomizationPackageTool in PowerShell Scripts
 ```powershell
 $cmd = "dlls\CustomizationPackageTools\bin\Release\net8.0\CustomizationPackageTools.exe"
 ```

---

## DLL Dependencies
All required DLLs used by the customization projects are stored under the lib/ directory. These DLLs are:
  - Referenced by .csproj files during build.
  - Used in the CI/CD pipeline for compiling DACs, Graphs, and custom business logic.
---

## How This Repo is Used in CI/CD
 - 1. Clone or Checkout this repo during the pipeline execution.
 - 2. Provide paths to:
      - bin/release (DLLs for build)
      - CustomizationPackageTools/.../CustomizationPackageTool.exe
 - Use these paths in your build or deployment scripts