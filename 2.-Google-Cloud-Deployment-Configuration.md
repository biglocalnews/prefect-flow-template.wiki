Shipping your code to the production environment preferred by this template requires a few introductory steps. These steps are arcane. They will be frustrating. But you will likely only have to do them once.

First you must install Google Cloud’s [gcloud](https://cloud.google.com/sdk/docs/install) command line tool and successfully use it to log into an account with the hosting service.

### Workload Identity Federation

If you don't have one already, use it to create a [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation) that will allow your GitHub Action to log in to your Google Cloud account. The instructions below are cribbed from the documentation for the [google-github-actions/auth](https://github.com/google-github-actions/auth#setting-up-workload-identity-federation) Action. Follow along in your terminal.

The first command creates a [service account](https://cloud.google.com/iam/docs/service-accounts) with Google. I will save the name I make up, as well as my Google project id, as environment variables for reuse. You should adapt the variables here, and others as we continue, to fit your project and preferred naming conventions.

```bash
export PROJECT_ID=my-project-id
export SERVICE_ACCOUNT=my-service-account
gcloud iam service-accounts create "${SERVICE_ACCOUNT}" \
  --project "${PROJECT_ID}"
```

Enable Google's IAM API for use.

```bash
gcloud services enable iamcredentials.googleapis.com \
  --project "${PROJECT_ID}"
``` 

Create a workload identity pool that will manage that will manage the GitHub Action's roles in Google Cloud's permission system.

```
export WORKLOAD_IDENTITY_POOL=my-pool
gcloud iam workload-identity-pools create "${WORKLOAD_IDENTITY_POOL}" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --display-name="${WORKLOAD_IDENTITY_POOL}"
```

Get the unique identifier of that pool.

```bash
gcloud iam workload-identity-pools describe "${WORKLOAD_IDENTITY_POOL}" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --format="value(name)"
```

Export the returned value to a new variable.

```bash
export WORKLOAD_IDENTITY_POOL_ID=whatever-you-got-back
```

Create a provider within the pool for GitHub to access.

```bash
export WORKLOAD_PROVIDER=my-provider
gcloud iam workload-identity-pools providers create-oidc "${WORKLOAD_PROVIDER}" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="${WORKLOAD_IDENTITY_POOL}" \
  --display-name="${WORKLOAD_PROVIDER}" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository" \
  --issuer-uri="https://token.actions.githubusercontent.com"
```

Allow a GitHub Action based in your repository to login to the service account via the provider.

```bash
export REPO=my-username/my-repo

gcloud iam service-accounts add-iam-policy-binding "${SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --project="${PROJECT_ID}" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/${WORKLOAD_IDENTITY_POOL_ID}/attribute.repository/${REPO}"
```

Now that your repository has permission to access Google Cloud via the service account, visit your repository's secrets panel and set the `GCLOUD_SERVICE_ACCOUNT` as the combination of your service account and project id. It should look something like, with your names inserted. 

```bash
my-service-account@my-project-id.iam.gserviceaccount.com
```

Now Ask Google to return the identifier of the provider we created for the service account.

```bash
gcloud iam workload-identity-pools providers describe "${WORKLOAD_PROVIDER}" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="${WORKLOAD_IDENTITY_POOL}" \
  --format="value(name)"
```

That will return a string that we will also need in our GitHub Actions. Go to your repository's secrets panel and store this variable as `GCLOUD_WORKLOAD_IDENTITY_PROVIDER`.

Finally, we need to make sure that the service account we created at the start has permission to muck around with Google Artifact Registry.

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/artifactregistry.admin"
```

To verify that worked, you can ask Google print out the permissions assigned to the service account.

```
gcloud projects get-iam-policy $PROJECT_ID \
    --flatten="bindings[].members" \
    --format='table(bindings.role)' \
    --filter="bindings.members:${SERVICE_ACCOUNT}@${PROJECT_ID}.iam.gserviceaccount.com"
```

### Prefect API key

TK

* `PREFECT_API_KEY`: An API key created in your Prefect dashboard
* `PREFECT_PROJECT_NAME`: The name of your Prefect project

### Google Artifact Registry repository

Go to the [Google Artifact Registry](https://console.cloud.google.com/artifacts) interface within your project. Create a new repository by hitting the button at the top. Tell Google it will be in the Docker format and then select a region. It doesn't matter which region. Save the name you give the repo and the region's abbreviation, which will be something like `us-west1`. 

### Flow storage configuration

You'll also need to edit the `get_storage` function in flow.py to include your Google Artifact Registry target. This is where the Docker image with your Python code will be shipped during a release.

```
"production": Docker(
    # An image containing the flow's code, as well as our Python dependencies,
    # will be compiled when `pipenv run prefect register` is run and then
    # uploaded to our repository on Google Artifact Registry.
    registry_url="your-registry-url",  # <-- Here's the docker registry where it will go
    image_name="your-google-artifact-registry-image-name", # <-- Here's the path within the registry to your image
    python_dependencies=[],  # <-- If you have any Python dependencies like `requests` you should add them here
),
```

### Do it live

Phew. That's it. Not you can go to the releases panel for your repo on GitHub, punch in a new version tag like `0.0.1` and hit the big green button. That should trigger a new process in your Actions tab, where the push of the tagged commit will trigger the release.