# Publish test builds to Firebase App Distribution

This guide explains how to enable the `publish_to_firebase` option of [`android-release.yaml`](../.github/workflows/android-release.yaml).

When it is enabled, the workflow uploads the signed APK to Firebase App Distribution, in addition to creating the GitHub release or pre-release. Testers are invited by email and install the app on their own Android phone. You do not need to register devices.

Repeat the setup for each app that uses the workflow.

## What you need to collect

| Value | Found in | Goes to |
|---|---|---|
| Firebase App ID | [Step 2](#2-copy-the-firebase-app-id) | `firebase_app_id` input |
| Tester group alias | [Step 3](#3-enable-app-distribution-and-add-testers) | `firebase_groups` input |
| Service account key (JSON) | [Step 4](#4-create-the-service-account-key) | `FIREBASE_SERVICE_ACCOUNT_JSON` secret |

The App ID and group alias are not secret. The service account key is.

## 1. Create the Firebase project and app

1. Open the [Firebase console](https://console.firebase.google.com) and create a project, or open an existing one. Google Analytics is not required.
2. Add an app to the project and choose **Android**.
3. Enter the package name. It must be exactly the `<ApplicationId>` in the app's `.csproj`. It is case-sensitive and cannot be changed after registration.
4. Click **Register app**.

You can skip the `google-services.json` and SDK steps. They are only needed if the app uses other Firebase products.

## 2. Copy the Firebase App ID

1. Open **Project settings** (gear icon) and select the **General** tab.
2. Under **Your apps**, select the Android app.
3. Copy the **App ID**, for example `1:1234567890:android:0a1b2c3d4e5f67890`.

Do not use the Project ID or the Project number.

## 3. Enable App Distribution and add testers

1. Open **App Distribution** in the Firebase console.
2. Select the Android app and click **Get started**. This is required before the first upload.
3. Open the **Testers & Groups** tab and create a group, for example `testers`.
4. Add the testers' email addresses. A group can have up to 200 testers.
5. Copy the group's **alias**. The workflow needs the alias, which can differ from the display name.

## 4. Create the service account key

The workflow uses this key to sign in to Firebase.

1. Open [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) in the Google Cloud console and select the **same project** as in step 1.
2. Click **Create service account** and name it, for example, `github-app-distribution`.
3. Assign the role **Firebase App Distribution Admin** and finish.
4. Open the service account and go to **Keys** > **Add key** > **Create new key** > **JSON**. The key file is downloaded.

> ⚠️ Never commit this file. Anyone who has it can manage App Distribution in your Firebase project. If it leaks, delete the key in Google Cloud and create a new one.

If key creation is disabled, an organization policy is blocking it. Ask your Google Cloud administrator to allow it.

## 5. Add the GitHub secret

Add the secret to the **app's repository**, not to this one.

1. Go to **Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
2. Name it `FIREBASE_SERVICE_ACCOUNT_JSON`.
3. Paste the full content of the JSON file, including the first `{` and the last `}`.
4. Save the secret, then delete the downloaded file.

## 6. Update the app's workflow

Example for `.github/workflows/android-release.yml` in the app's repository:

```yaml
name: Android build

on:
  workflow_dispatch:
    inputs:
      stable_release:
        description: 'Stable release (unchecked = pre-release)'
        type: boolean
        default: false
      publish_to_firebase:
        description: 'Publish to Firebase testers'
        type: boolean
        default: true

permissions:
  contents: write

jobs:
  build-android:
    uses: SkJonko/Centralized-Workflow-YAMLs/.github/workflows/android-release.yaml@main
    with:
      project_path: './src/MyApp/MyApp.csproj'
      version_name: '1.0'
      release_title: 'MyApp'
      create_github_release: ${{ inputs.stable_release }}
      publish_to_firebase: ${{ inputs.publish_to_firebase }}
      firebase_app_id: '1:1234567890:android:0a1b2c3d4e5f67890'
      firebase_groups: 'testers'
    secrets:
      KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
      KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
      KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
      KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
      FIREBASE_SERVICE_ACCOUNT_JSON: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_JSON }}
```

- To use several groups, separate the aliases with commas: `'testers,qa-team'`.
- If `firebase_groups` is empty, the APK is uploaded but no testers are notified.

## 7. Run the workflow and check the result

1. In the app's repository, go to **Actions**, select the workflow and click **Run workflow**.
2. When it finishes, open **App Distribution** in the Firebase console. The new build is listed there.

Builds are available in Firebase for 150 days.

## For testers: install the app

1. Open the invitation email on the Android phone, sign in with a Google account and accept it. An invitation expires after 30 days and can be accepted only once.
2. Install the **Firebase App Tester** app when prompted (recommended).
3. Select the app and download it. If Android asks, allow installing apps from this source.

If the phone already has a version signed with a different key, such as a debug or Google Play version, uninstall it first. This deletes the app's local data.

## Troubleshooting

| Problem | What to check |
|---|---|
| `firebase_app_id is required when publish_to_firebase is true` | The `firebase_app_id` input is missing or empty. |
| `FIREBASE_SERVICE_ACCOUNT_JSON is missing or is not a valid service account key` | The secret exists in the app's repository, is passed under `secrets:` and contains the full JSON. |
| Permission denied (403) during upload | The service account has the **Firebase App Distribution Admin** role and belongs to the same project as the app. |
| App not found (404) during upload | The App ID is correct and **Get started** was clicked in App Distribution. |
| Package name error | The package name in Firebase matches the app's `<ApplicationId>`. |
| Error about groups | `firebase_groups` contains existing group **aliases**, not display names. |
| The build is in Firebase but testers got no email | `firebase_groups` is set and the group contains the testers. Also check the spam folder. |

## References

- [Distribute Android apps using the Firebase CLI](https://firebase.google.com/docs/app-distribution/android/distribute-cli)
- [Manage testers and groups](https://firebase.google.com/docs/app-distribution/manage-testers)
- [Get set up as a tester](https://firebase.google.com/docs/app-distribution/get-set-up-as-a-tester?platform=android)
