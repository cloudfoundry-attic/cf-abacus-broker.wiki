The steps below describe the procedure for deploying the Abacus service dashboard:

1. Change the [manifest.yml](https://github.com/cloudfoundry-incubator/cf-abacus-broker/blob/master/lib/cf/dashboard/manifest.yml) with appropriate values.

   * **API** Cloudfoundry API endpoint
   * **AUTH_SERVER** Authorization server endpoint
   * **CF_CLIENT_ID** Dashboard Client ID
   * **CF_CLIENT_SECRET** Dashboard Client Secret
   * **CF_COOKIE_SECRET** Cookie Secret
   * **PROVISIONING** Provisioning endpoint


```
API: https://api.<system_domain>
AUTH_SERVER: https://uaa.<system_domain>
CF_CLIENT_ID: abacus_db_client
CF_CLIENT_SECRET: secret
CF_COOKIE_SECRET: secret
PROVISIONING: abacus-provisioning-plugin
```
2. Create a UAA client with the following definition:

```
scope: openid,cloud_controller_service_permissions.read,cloud_controller.read,abacus.usage.read,abacus.usage.write
authorities: abacus.usage.read,abacus.usage.write,uaa.none
authorized_grant_types: authorization_code,refresh_token
redirect_uri: https://abacus-service-dashboard.<application_domain>/manage/instances/*
```
Note:

- The UAA client's `redirect_uri` must match the host chosen for the dashboard application
- The UAA client's name and secret must match the values provided in the manifest
- Run `uaac client add abacus_db_client -i` to create the UAA client interactively

3. Run the following commands
```
cd lib/cf/dashboard
npm run cfpack
npm run cfpush
```