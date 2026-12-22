# 📦 Centralized Workflow YAMLs

A centralized repo of reusable [GitHub Actions](https://docs.github.com/actions) workflows designed for:

- ✅ .NET NuGet publishing  
- 🔄 CI/CD pipelines  
- 📁 Central management of GitHub Actions logic across repositories

---

## 🛠️ Available Workflows

| Workflow Name                | Description                                               |
|-----------------------------|-----------------------------------------------------------|
| `nuget-publish-template.yaml` | Builds, tests, packs, and publishes .NET NuGet packages   |
| `deploy-nuget.yaml`             | Deploys pre-built NuGet packages to nuget.org; meant to be called by other workflows. |
| `notify-discord.yaml`           | Sends a notification to a Discord channel with your desired message. |
| `run-tests.yaml`                | Discovers test projects, runs unit tests with code coverage, and uploads a coverage report. Supports skipping via input. |
| `validate-nuget.yaml`           | Validates NuGet package metadata and structure using Meziantou's NuGet validation tool. |
| `android-release.yaml`          | Builds signed APK and AAB files for .NET MAUI Android applications with release versioning. |

---
**nuget-publish-template.yaml**

The **nuget-publish-template.yaml** workflow is a reusable GitHub Actions template for automating the build, test, validation, and publication of .NET projects as NuGet packages. Designed to be invoked via workflow_call from other repositories, it streamlines the entire CI/CD process for .NET libraries.


### Inputs

| Name             | Type    | Required | Default     | Description                                      |
|------------------|---------|----------|-------------|--------------------------------------------------|
| `project_name`   | string  | Yes      |             | Name of the project/package.                     |
| `project_path`   | string  | No       | `./`        | Path to the project file or directory.           |
| `dotnet_version` | string  | No       | `9.0.x`     | .NET SDK version to use for build and publish.   |
| `need_run_test`       | boolean | No       | `true`      | Whether to run tests before packaging.           |

### Secrets

| Name             | Required | Description                                 |
|------------------|----------|---------------------------------------------|
| `NUGET_APIKEY`   | Yes      | API key for publishing to NuGet.org.        |
| `DISCORD_WEBHOOK`| Yes      | Discord webhook URL for notifications.      |

---

## ⬇️ How to Use

In your repository, create or update a workflow file like `.github/workflows/publish.yml`:

```yaml
name: Publish NuGet Package

on:
  workflow_dispatch:
  push:
    tags:
      - 'v*.*.*'

jobs:
  publish:
    uses: SkJonko/Centralized-Workflow-YAMLs/.github/workflows/nuget-publish-template.yml@main
    with:
      project_path: './MyProject.sln'
      project_name: 'MyProject'
      need_run_test: true
    secrets:
      NUGET_APIKEY: ${{ secrets.NUGET_APIKEY }}
      DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
```

> ✅ Note: Replace @main with a tag or commit SHA for version pinning (recommended for stability).

---

**android-release.yaml**

The **android-release.yaml** workflow is a reusable GitHub Actions template for building and publishing signed Android release packages (.apk and .aab) for .NET MAUI applications. It handles keystore management, signing configuration, and artifact generation.

### Inputs

| Name             | Type    | Required | Default                  | Description                                      |
|------------------|---------|----------|--------------------------|--------------------------------------------------|
| `project_path`   | string  | Yes      | `src/myApp/myApp.csproj` | Path to the MAUI project file.                   |
| `version_name`   | string  | Yes      | `1.0`                    | Version prefix (e.g., 1.0). The build date and time are appended, see [Versioning](#versioning). |
| `release_title`  | string  | Yes      | `MyApp Release`          | Title/name of the release.                       |
| `release_notes`  | string  | No       |                          | What changed, for testers. Firebase shows it under the version line (cut at 15,000 characters); the GitHub release shows it above the generated notes. Multi-line text is fine. |
| `create_github_release` | boolean | No | `true`                  | `true` creates a stable GitHub release, `false` creates a GitHub pre-release tagged `v<version>-pre`. The APK/AAB are attached in both cases. |
| `publish_to_firebase` | boolean | No   | `false`                  | Also publish the APK to Firebase App Distribution, in addition to the GitHub release/pre-release. |
| `firebase_app_id` | string | No        |                          | Firebase App ID. Required when `publish_to_firebase` is `true`. |
| `firebase_groups` | string | No        |                          | Comma-separated Firebase tester group aliases. If empty, testers are not notified. |
| `dotnet_version` | string  | No       | `10.0.x`                 | .NET SDK version to use for build and publish.   |

### Secrets

| Name                | Required | Description                                        |
|---------------------|----------|----------------------------------------------------|
| `KEY_ALIAS`         | Yes      | Alias of the key in the keystore.                  |
| `KEY_PASSWORD`      | Yes      | Password for the private key.                      |
| `KEYSTORE_PASSWORD` | Yes      | Password for the keystore file.                    |
| `KEYSTORE_BASE64`   | Yes      | Base64-encoded keystore file for signing APK/AAB. |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | No | JSON key of a service account with the `Firebase App Distribution Admin` role. Required when `publish_to_firebase` is `true`. |

### Versioning

The version is generated from the UTC build date and time. For `version_name: '1.0'` built on 19 Dec 2026 at 14:30 UTC:

| Value            | Format                      | Example                |
|------------------|-----------------------------|------------------------|
| Version name     | `<version_name>.yyMMdd.HHmm` | `1.0.261219.1430`      |
| Version code     | `yy` + day of year + `HHmm` | `263531430`            |
| Stable tag       | `v<version name>`           | `v1.0.261219.1430`     |
| Pre-release tag  | `v<version name>-pre`       | `v1.0.261219.1430-pre` |

A later build always gets a higher version code, whichever workflow file started it, so Android accepts it as an update. Builds of the same app started in the same minute can get the same version.

> ⚠️ Once a build with this version code is installed or published, you cannot go back to smaller version codes.

### Usage Example

In your repository, create or update a workflow file like `.github/workflows/android-release.yml`:

```yaml
name: Build Android Release

on:
  workflow_dispatch:
  push:
    tags:
      - 'android-v*.*.*'

jobs:
  build-android:
    uses: SkJonko/Centralized-Workflow-YAMLs/.github/workflows/android-release.yaml@main
    with:
      project_path: './src/MyApp/MyApp.csproj'
      version_name: '1.0'
      release_title: 'MyApp Android Release'
      create_github_release: false # false = pre-release
      publish_to_firebase: true
      firebase_app_id: '1:1234567890:android:abc123'
      firebase_groups: 'testers'
      release_notes: ${{ github.event.inputs.release_notes || github.event.pull_request.body }}
      dotnet_version: '10.0.x'
    secrets:
      KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
      KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
      KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      FIREBASE_SERVICE_ACCOUNT_JSON: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_JSON }}
```

> ✅ Note: Ensure your Android signing credentials are securely stored as repository secrets. The KEYSTORE_BASE64 should be generated by encoding your .keystore file in base64 format.

> 📱 To enable `publish_to_firebase`, follow the [Firebase App Distribution setup guide](docs/firebase-app-distribution.md).

# 🎯 Benefits

- Reusable, DRY GitHub Actions
- Fast setup across multiple repos
- Maintenance in one place
- Supports secure and stable versioning

# 📚 Resources

- [GitHub Reusable Workflows Documentation](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [Including README in NuGet Packages](https://learn.microsoft.com/en-us/nuget/nuget-org/package-readme-on-nuget-org)
