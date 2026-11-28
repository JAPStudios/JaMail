# Connect JAPStudios/JaMail to Google Cloud

Project: `jmail-420719`
Repository: https://github.com/JAPStudios/JaMail
Recommended Google Cloud service: Cloud Build, using Cloud Build repositories (2nd gen)

## What the connection does

The GitHub connection authorizes Google Cloud Build to read the selected GitHub repository. A Cloud Build trigger then listens for pushes or pull-request events and runs the build configuration stored in that repository. This is a source-control/build integration. It does not by itself deploy the Wix site, create a mailbox service, provision a Compute Engine VM, or migrate email data.

## Required repository preparation

The repository currently combines Wix/Velo files, Android files, and Python/Node experiments. It does not yet have a verified production build-and-deploy configuration. Do not create a trigger that publishes to production until the application build command, deployment target, credentials, and rollback process have been verified.

A safe first integration is a CI-only trigger that validates the repository without deploying or changing live services. Add and test a `cloudbuild.yaml` only after defining the exact checks that work for the current repository. Do not store GitHub tokens, OAuth secrets, Wix API keys, or deployment credentials in the YAML file or Git history. Use Secret Manager and narrowly scoped service accounts for secrets and deployment permissions.

## Connect the GitHub repository in Google Cloud

1. Open the Cloud Build Repositories page: https://console.cloud.google.com/cloud-build/repositories/2nd-gen?project=jmail-420719
2. Confirm that the selected project is `jmail-420719`.
3. Select the 2nd generation repositories tab and choose **Create host connection** (or **Connect repository**, depending on the console view).
4. Choose GitHub and authorize/install the Google Cloud Build GitHub App for the GitHub account that can administer `JAPStudios/JaMail`.
5. In GitHub's installation screen, grant access to **Only select repositories** and select `JAPStudios/JaMail`, rather than granting access to every repository.
6. Return to Google Cloud Build, select the GitHub connection, select `JAPStudios/JaMail`, and link it.
7. Confirm the repository appears under Cloud Build repositories for the selected Google Cloud project and region.

Official Google instructions: https://docs.cloud.google.com/build/docs/automating-builds/github/connect-repo-github?generation=2nd-gen

## Create a CI trigger

1. Open https://console.cloud.google.com/cloud-build/triggers?project=jmail-420719
2. Select the same region used for the repository connection.
3. Create a trigger for `JAPStudios/JaMail`.
4. Initially select a push to a branch event for `main`, or a pull-request event with approval controls.
5. Select the repository's `cloudbuild.yaml` after it has been added and independently tested.
6. Save the trigger and make a harmless test commit. Confirm the build starts and inspect its logs and result.

Official trigger instructions: https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers

## Deployment is a separate configuration

After CI validation works, a separate deployment stage can be added for a chosen target such as Compute Engine or Cloud Run. That requires a working application artifact, a deployment design, a dedicated runtime service account with least-privilege IAM permissions, secret bindings, health checks, logging, rollback, and budget controls. The repository's current Wix configuration and mixed application files do not establish which deployment target is correct.

For a Wix-hosted website, Cloud Build is not automatically a Wix publishing mechanism. A Wix deployment integration would require a supported Wix CLI/API workflow and the necessary Wix credentials, kept in Secret Manager. Do not assume that a successful Cloud Build equals a successful Wix publish.

## Current execution status

This document is instructions only. No Google Cloud Build GitHub App authorization, host connection, repository link, trigger, build, VM, Cloud Run service, or Wix deployment has been created through this session. The available connected tools do not expose Google Cloud project administration or Cloud Build operations. The GitHub-side configuration change can be committed here, but the GitHub App authorization step must be completed in the Google Cloud console by an account with the necessary project and GitHub permissions.
