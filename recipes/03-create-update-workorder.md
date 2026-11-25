# 03 · Creating and updating work orders

**Goal:** create a work order, update it, and approve it, all through the API.

> Tested on: Maximo Manage 9.0 (sandbox with the Maximo demo data)

Every call in this recipe writes to Manage. Run it in a non-production environment.

## Create

```http
POST https://<workspace>.manage.<instance>.<domain>/maximo/api/os/mxapiwodetail?lean=1
apikey: <your-api-key>
Content-Type: application/json
properties: wonum,status,href

{
  "siteid": "BEDFORD",
  "description": "Inspect pump vibration",
  "assetnum": "11430",
  "worktype": "CM"
}
```

For example: `https://main.manage.inst1.apps.example.com/maximo/api/os/mxapiwodetail?lean=1`

Below is what your Postman should look like before you click the blue **Send** button. Set the body to **raw** and **JSON**, and add the `apikey`, `Content-Type` and `properties` headers on the **Headers** tab.

![Postman POST request to /maximo/api/os/mxapiwodetail with a raw JSON body for a new work order](../images/postman-create-workorder-body.png)

A **201 Created** means the work order exists. The `properties` header asks Maximo to send back the fields you list:

```json
{
  "wonum": "1201",
  "status": "WAPPR",
  "status_description": "Waiting on approval",
  "href": "https://<workspace>.manage.<instance>.<domain>/maximo/oslc/os/mxapiwodetail/_QkVERk9SRC8xMjAx"
}
```

(Trimmed. You also get the `_collectionref` links from [recipe 02](02-querying.md).)

Without the `properties` header you still get a 201, but the body is empty. The new record's URL is in the `Location` response header instead.

Keep the `href`. Every call below goes to that URL.

## Update

POST to the record's `href` with `x-method-override: PATCH`. Send only the fields you're changing:

```http
POST <href>?lean=1
apikey: <your-api-key>
Content-Type: application/json
x-method-override: PATCH

{
  "description": "Inspect pump vibration and alignment",
  "wopriority": 2
}
```

A **204 No Content** means it worked. There's no body. To see the result, GET the `href` (or add the `properties` header to the PATCH).

## Approve

Use the `changeStatus` action:

```http
POST <href>?lean=1&action=wsmethod:changeStatus
apikey: <your-api-key>
Content-Type: application/json
x-method-override: PATCH

{
  "status": "APPR",
  "memo": "Approved through the API"
}
```

Another **204**. Reading the work order back shows `"status": "APPR"` and `"status_description": "Approved"`.

In Postman these are **03a Create work order**, **03b Update work order** and **03c Approve work order**. 03a saves the new `href` in the collection variable `woHref`, so 03b and 03c go to the work order you just created.

## Gotchas

- **`changeStatus` vs patching `status`.** On the Manage 9.0 sandbox, a plain PATCH with `"status": "APPR"` also approved the work order and wrote a status history row. Only `changeStatus` saved the memo on that row. Use `changeStatus` so the history shows why the status changed.
- **No site, no work order.** Leave `siteid` out of the create and you get a 400: `BMXAA4153E - null is not a valid site`. Send `siteid` in the payload, or make sure the user's default site is set.
- **Approved work orders lock the plan.** After approval, adding plan labor to the work order returns a 400: `BMXAA4606E - Work plan labor editing not enabled for Work Order ... which has a status of APPR`. Build the plan while the work order is still WAPPR.
