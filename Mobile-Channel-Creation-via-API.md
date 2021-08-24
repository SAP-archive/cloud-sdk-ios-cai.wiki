In the *Community Edition* you create a mobile channel via the [/channel](https://reverseproxy.cai.tools.sap/docs/api-reference/#channels) API.
 
```bash
# create a mobile channel
curl -X POST "<BaseUrl>/connect/v1/channels" \
-H "X-Token: Token <DeveloperToken>" \
-H "Content-Type: application/json" \
-d '{"type":"mobile","slug":"<desiredChannelSlug>","connectionTarget": "SAP_Product","targetSystem": "MobileBot","isActivated":true}'
```

## Staging

For bots created in Staging (https://cai-staging.tools.sap/) please use `https://api.staging-sapcai.com` as baseUrl

## Production

For bots created in Production (https://cai.tools.sap/) please use `https://api.cai.tools.sap` as baseUrl

