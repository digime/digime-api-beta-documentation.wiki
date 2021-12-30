# WIP - Update to v1.6
# List User Files
We can use this endpoint to list files in a user's digi.me library

```
GET /v1.5/permission-access/query/<sessionKey>
```

## Path Parameters

| Parameter | Required | Description | Type |
|-|-|-|-|
| `sessionKey` | Yes | A valid [session key](./session.md). | string |


## Request Headers

| Parameter | Required | Description | Type |
|-|-|-|-|
| `Accept` | Yes | The content types, expressed as MIME types, the client is able to understand. Use `application/json`. | string |

---
## Sample Request

```
curl --location --request GET 'https://api.digi.me/v1.5/permission-access/query/wKEqOoh5kb3yZJtpgdKvmMaiZXrZ6eHx' \
--header 'Accept: application/json'
```
---

## Sample Response

```
200 OK
{
  "status": {
    "details": {
      "3_438743763": {
        "state": "completed"
      },
      "4_43232363": {
        "state": "partial",
        "error": {
          "status": <error status>,
          "statusCode": <error status code>,
          "message": <error message>,
        }
      }
    },
    "state": "completed"
  },
  "fileList": [{
      "name": "18_1_3_1_2_D200805_1.1.0.0.json",
      "objectVersion": "1.0.0",
      "updatedDate": 1604415301230
    },
    {
      "name": "18_1_3_1_2_D200710_1.1.0.0.json",
      "objectVersion": "1.0.0",
      "updatedDate": 1604415404214
    }
  ]
}
```

### Response Definitions

| Response item | Description | Data type |
|-|-|-|
| `status` | The current sync status of the user library. | [LibraryDetail](#librarydetail) |
| `fileList` | The current list of files in the user library. | [FileDetail](#filedetail)[] |

#### LibraryDetail

| Property | Description | Type |
|-|-|-|
| `state` | Current status of the library. | [LibraryStatus](#librarystatus) |
| `details` | Details of each account in user library. | [AccountDetails](#accountdetails) |

#### LibraryStatus

| Value | Description |
|-|-|      
| `pending` | Request is pending user permission. |
| `running` | User permission granted. Sync is running in the library. Some files may be available and new files may be added to the library. |
| `completed` | Syncs have completed. No new files will be added to the list and all files (if any) are published in files list at this point. |
| `partial` | (Some of) Dependent sync(s) failed or timed out. Some files may be available. No new files will be added to the files list at this point. |

#### AccountDetails

| Property | Description | Type |
|-|-|-|
| `state` | Current status of the library. | [LibraryStatus](#librarystatus) |
| `error` | Optional. Details of any error with this account. | [Error](#error) |


#### Error

| Property | Description | Type |
|-|-|-|
| `status` | Error status. | string |
| `statusCode` | Error Status Code. | number |
| `message` | Error Message. | string |

#### FileDetail

| Property     | Description       | Type      |
| ---           | ---               | ---       |
| `name` | File Name | string |
| `objectVersion` | The version of the service group object. | string |
| `updatedDate` | Updated timestamp in **milliseconds**. | number |

### Response Errors

Subject to [Application](./errors.md#application-errors), [Contract](./errors.md#contract-errors), [General](./errors.md#general) and [OAuth](./errors.md#oauth-errors) related errors.

---

# Get File
We can use this endpoint to retrieve a file from user library
```
GET /v1.5/permission-access/query/<sessionKey>/<fileName>
```

## Path Parameters

| Parameter     | Required  | Description       | Type      |
| ---           | ---       | ---               | ---       |
| `sessionKey`         | Yes       | A valid [session key](./session.md).    | string    |
| `fileName`         | Yes       | A valid file name in user library.   | string    |


## Request Headers

| Parameter     | Required  | Description       | Type      |
| ---           | ---       | ---               | ---       |
| `Accept` | Yes | The content types, expressed as MIME types, the client is able to understand. Use `application/json`. | string |

---
## Sample Request 

```
curl --location --request GET 'https://api.digi.me/v1.5/permission-access/query/wKEqOoh5kb3yZJtpgdKvmMaiZXrZ6eHx/18_1_3_1_2_D201908_1.1.0.0.json' \
--header 'Accept: application/json' \
--data-raw ''
```

---

## Sample Response
```
  200 OK
  X-Metadata: eyJmaWxlTWV0YWRhdGEiOnsib2JqZWN0Q291bnQiOjIsIm9iamVjdFR5cGUiOiJwb3N0Iiwib2JqZWN0VmVyc2lvbiI6IjEuMC4wIiwic2VydmljZUdyb3VwIjoic29jaWFsIiwic2VydmljZU5hbWUiOiJ0d2l0dGVyIn0sInN0YXR1cyI6eyJkZXRhaWxzIjp7IjNfOTQ0NjQ0MiI6eyJzdGF0ZSI6ImNvbXBsZXRlZCJ9fSwic3RhdGUiOiJjb21wbGV0ZWQifX0

  "Fhy02Lo01W9HdmYnQ5gkXPxwF3Wtf3UJjtJJplko8FygfdYFfafxgt2yfJXhgaXe2qBgW4oRK1FzxN8blhV4lhgeUkaHtCjhg43JbaLu+gJXc+VMnqssFQI9+58JZFrXMa/BDMG/qqrY3bcerxJ6szQFX18IG+Qf+HN4y59OtRLWR6Ap/XKTL5R2i5LG76S3qNVqPnpAuK+yqpd+I+8gnNW/+jvNZ3CVEXaIvpC1Ey9FilY1SPf/B/zl2dHQg58NPJ+HMKV6mZGOZzSn/Pim2wnFjHxIHDxvQIgr7mKQ35qkTxMGRwAiFAVVNFYpJjyY4HyhwR5zCIp50H7uQZ7h/w4d+FEbnmotl0/GqGkmtrVqp+D7CYrYhvcV33xbGiw1MLeMg/4G1+ZxG6S4cCzKCbUzWEPoIPvLw6RDvYzrHarZkWN94TCcFI7J3oFt5NAclHNUp3XxerA82sMjpeLjT6gghD93M3AVUvdes+ZQILGKpNMje03ozQdi3Tc+RcMSrpVadYFCgcP/xkyLiPO/kycOPy22Imp8lKzPk1vBvMcDmuJ9YAdTWWndEHPEZnMnVfiMN5TqOV+t88RNUm1SfC+pEFVqSrl/e8XIqyjjSclOUqvw3jVowByExEBHKHXTq2bNTgAEbdRUoTYAK4d0dMwOX0MRbxlquc1zLL+F7u9D+xjiuREoX78Z/H4uPEuIsAlQUPYZGevgNE06EZhFEMAC7HbShwBGhbD16YOsla1r429Q6NsLH/lyFm5X3FJ5XdazntdvQ5QBctKal500xhqqiUBOwnvmvh5qASSMtP9LpJvNlbDOwwYbJRGvHJLN4h/h1Ah3fkcYBFTtUypJuzvgtFfGASW1X1etDeOEGA+wTBZ/fANv7JhJqLgBfzeQ/3TtV5TIvzUWwDfw0oYzMLcahG17ZYPZcGVDkXGSjzWIHhHAPIULtUejfySLsyE1A2lvQen3b/ErigRkSGwBNjpC1uLvsG+DBruQwTkDvir7lmV4H2MiEySRFwcI0tI8PipJ3ickKLtw/dP9XA9upwuBYcA1Zaevy7CQ9+7vnh5PUzw7ZdDV1IIkBN+Ftc7oZ4r/5ATE/D38xhCwUx3xzFoez4/7Fwf0Rr0DHcJ0X1vGCHRxyJGhvSy27Y0IonwyZ0mgCKYyxNK6/sr9cgpro2Q4NoX/ADYBdUksvpfXl3GbNnX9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"
```
### Response Header

| Parameter     | Description       | Type      |
| ---           | ---               | ---       |
| `X-Metadata` | Base64 encoded JSON object describing the file contents in human readable format. | string    |

See [decyption](./decryption.md) to learn about user data decryption.

### Response Errors

Subject to [Application](./errors.md#application-errors), [Contract](./errors.md#contract-errors), [General](./errors.md#general) and [OAuth](./errors.md#oauth-errors) related errors.