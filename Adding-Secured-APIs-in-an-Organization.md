APK supports organization/tenant isolation to enable multiple organizations to use the platform independently. Organizations can be managed in the Control Plane, and data can be isolated in the Data Plane. Thereby, for example if an API named `sample-api` was created in organization `org1`. Users who have a default token will not be allowed to access details of `sample-api` API and invoke it. Instead, users will be able to retrieve API details of `sample-api` and inoke it only if they have a token that was generated based on the `org1` organization.

## Step 1 - Create an Organization
Let's add the organization CR for `org1` to the namespace to create a new organization.

1. Navigate to the `samples` directory, which has the CR for the `org1` organization.
   ```
   cd developer/tryout/samples
   ```

1. Create an organization.

      ```
      Kubectl apply -f sample-organization.yaml -n apk
      ```

      ```
      apiVersion: cp.wso2.com/v1alpha1
      kind: Organization
      metadata:
       name: org1
      spec:
       displayName: org1
       enabled: true
       name: org1
       organizationClaimValue: org1
       serviceListingNamespaces:
         - '*'
       uuid: 01edb285-6304-1b20-a090-4d02067ed56e
      ```

     After adding the organization named `org1` it will be added to the system (Data Plane).

## Step 2 - Create an API with an Organization

Create an API that is associated to an organization.

1. Navigate to the `samples` directory, which has the CR for the `sample-api` API.

     ```
     cd developer/tryout/samples
     ```

1. Open the `sample-api.yaml` file and add the organization UUID, which was generated in Step 1 to the API definition.

    ```
      spec:
       apiDisplayName: http-bin-api
       apiType: REST
       apiVersion: 1.0.8
       context: /http-bin-api/1.0.8
       definitionFileRef: swagger-definition-http-bin-api
       prodHTTPRouteRef: prod-http-route-http-bin-api
       sandHTTPRouteRef: sand-http-route-http-bin-api
       organization: 01edb285-6304-1b20-a090-4d02067ed56e
    ```

## Step 3 - Get an access token

By default, APK supports the non-production IDPs. However, APK also supports the following IDPs - Asgardeo and Auth0

> **Note**
>
> Make sure that Helm chart is installed.

1. Use [Postman](https://github.com/wso2/apk/blob/main/test/postman-tests/README.md) to get the access token from Non-prod IDP.

    Use following details.

     - Grant Type - `Authorization Code`
     - Callback URL- `http://httpbin.org`
     - Auth URL - `https://idp.am.wso2.com:9095/oauth2/authorize`
     - Access Token URL - `https://idp.am.wso2.com:9095/oauth2/token`
     - Client ID - `45f1c5c8-a92e-11ed-afa1-0242ac120002`
     - Client Secret - `4fbd62ec-a92e-11ed-afa1-0242ac120002`

    After you generate the token you will be redirected to non-production IDP Login UI.

1. Login using the following details.

    - **userName** - `org1user`
    - **Password** - `org1user`
    - **Organization** - `org1` (The name of the organization that you created before in Step 1).

     You will receive the JWT access token.

## Step 4 - Invoke the API

Use the JWT token that you received in the previous step to invoke Runtime API.
