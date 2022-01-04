# New user, Consent contract (+ optional source on-board)

## Authorization
Acquire a preauthorization code (`POST /v1.6/oauth/authorize`) as per [Authorization](Authorization)

#### Generating JWT token
Use `PS512` algorithm for signing jwt with respective `privateKey` for `contractId` being used. In order to verify JWT signature respective `publicKey` should be used.

`clientId` used in JWT token is composite id in format <`appId`>_<`contractId`>

JWT token example payload (as per [JWT](JSON-Web-Token-(JWT))):

```json
{
   "client_id":"0jLwGICJEZQHxjieBiiq3kbSh9akSbNT_2gby1mba5niApxE3KqZqDkuEgjuBNITI",
   "code_challenge":"C_lvr4L5yiNcRefrUp03ZFDWb0QIctqpxL7DomsRAog",
   "code_challenge_method":"S256",
   "nonce":"13s3kzWcSol7LdLx5gwANUXgwiXi12Re",
   "redirect_uri":"https://api.test.com/callback",
   "response_mode":"query",
   "response_type":"code",
   "state":"YQumpIjZAQk5uXnIwFyBooUw7OQfeUsL",
   "timestamp":1640775547776
}
```

Authorize request example:

```shell
curl -i -X POST \
   -H "Content-Type:application/json" \
   -H "Accept:application/json" \
   -H "Authorization:Bearer eyJhbGciOiJQUzUxMiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiIwakx3R0lDSkVaUUh4amllQmlpcTNrYlNoOWFrU2JOVF9MUGdkNEllQnVlZ3JFSkJ2NzdVRWZqTE9GOFZtRDNLZSIsImNvZGVfY2hhbGxlbmdlIjoiQ19sdnI0TDV5aU5jUmVmclVwMDNaRkRXYjBRSWN0cXB4TDdEb21zUkFvZyIsImNvZGVfY2hhbGxlbmdlX21ldGhvZCI6IlMyNTYiLCJub25jZSI6IjEzczNreldjU29sN0xkTHg1Z3dBTlVYZ3dpWGkxMlJlIiwicmVkaXJlY3RfdXJpIjoiaHR0cHM6Ly9hcGkudGVzdC5jb20vY2FsbGJhY2siLCJyZXNwb25zZV9tb2RlIjoicXVlcnkiLCJyZXNwb25zZV90eXBlIjoiY29kZSIsInN0YXRlIjoiWVF1bXBJalpBUWs1dVhuSXdGeUJvb1V3N09RZmVVc0wiLCJ0aW1lc3RhbXAiOjE2NDA3ODA4Mzk0ODV9.GEMfnYI71GJVqDUm6_6ZcGmcIyyNPyxYECVayLCQ0eGsTlGF7RGMR2uqfk5wpgHGo13UXP11--3axC-VWA6BRSAwOj8O2U1yMSXl5uPf1FM-zD-UMwvtaUv9h-OvlPUtxo4gumvkWvUwtK-TUSWcyOQvifR8bXxjFLfJmJc71KyW2IjqPIGED6bsTDhZBbpYKL1eKCK1_3C2sI__9WKDhSO8CXNNjQ2GwMdbwS9WrUGY8FpA0Ogs5oLniUDuxHEXH3LHWU1GrhPSdKVl28_HfuMYAGuHxPsoqpF1F9pZLItK6VenviAHHI2TSlfhpyQh1ph3n5yJTzFwuDXJOxfC6Q" \
 'https://api.digi.me/v1.6/oauth/authorize'
 ```
 
 Authorization response example:
 
 ```json
 {
    "session": {
        "expiry": 1640784470213,
        "key": "26n6ZqAqXqMxolfev3ulZqvOIjWA9QJB"
    },
    "token": "eyJhbGciOiJQUzUxMiIsImprdSI6Imh0dHBzOi8vYXBpLmRpZ2kubWUvdjEuNi9qd2tzL29hdXRoIiwia2lkIjoiaHR0cHM6Ly9kaWdpbWUtcHJvZC1rZXktdmF1bHQudmF1bHQuYXp1cmUubmV0L2tleXMvb2F1dGgvNmJhZmFkZTU2ODg0NDRlZjk0YzU5NzBjMjFiMjFiOTIiLCJ0eXAiOiJKV1QifQ.eyJwcmVhdXRob3JpemF0aW9uX2NvZGUiOiI3ZmM4YmQzMTM1ZGI1MmM0ZmU3YTcxM2YxOTViYjEzYThjNTE1M2E4ZWZjZjM4ZTEyNDQxZjQ4Nzc2ZmVhNTcwYTJiNGM1YWQ2NjMxOGQ1ZTg4Nzg4NGM4NDNiNzI4MDY1YjI1MDI0ZWIxYWVkOWVkMGU4ZjAzMTM2ODUwZTVkYTVkZGQ4YWY1ODgzYzgxMzc5YzMwODI4Zjc5OTVjYTgyIn0.Mnzn78kR2TtqptpliRrszssQzm7vGDyn64JgnURdEeHFi8VqD80i9dMFhEQL9298x52cB4Lbub-mA-qBGuc2jlVIi0G_0uRGmdrFDNM5kub_Xaaf2lXXKp7UN7FJoatEOBEA5DHeC9F7mcPoHU5rugFJ_5bqRjidq35qbqcom2UUbEEzGcYfj2kUpln_0V-QDVea_LZwnc6Wn718Vl8ucwpth54YkFwUUOjG2XaDcMzrd6_EGS8v6XOd434DjQ_jawMu-tmSAPTcy_A4ndsexb3l4L0IQIlQ97z8G_a0lawcJQW6XNRbPQ3L9vD9Mf7l9zVN-pXkZQVhe6PuNTyZaA"
}
```

## User consent

Decode token from authorization response to obtain `preauthorization_code`. Use `preauthorization_code` to open SaaS client in browser with following url: `https://api.digi.me/apps/saas/authorize?code=<preauthorization_code>&callback=<redirect_uri>&service=<serviceId>`

Parameter `service` MUST be passed in order to onboard specific service for which data is fetched. This is needed only temporary as it should be derived from contract.

Most common services:

| Service Id | Service Name |
-------------|---------------
| 1          | Facebook     |
| 2          | Twitter      |
| 420        | Instagram    |

Full list of services can be found on digi.me developers [page](https://developers.digi.me/docs/references/services).

Example: 
```
https://api.digi.me/apps/saas/authorize?code=7fc8bd3135db52c4fe7a713f195bb13a8c5153a8efcf38e12441f48776fea570a2b4c5ad66318d5e887884c843b728065b25024eb1aed9ed0e8f03136850e5da5ddd8af5883c81379c30828f7995ca82&callback=https://api.test.com/callback&service=1
```

User is redirected to specified callback url with `code` as query parameter in redirect url.

Example:
```
https://api.test.com/callback?state=YQumpIjZAQk5uXnIwFyBooUw7OQfeUsL&code=93de95bee0aa7591482bad4ba72b64e5d11eb1577c2c218f63ee18d7536c972a5bce8951c06682d2673839efa4ef679d5b179b47c37520de75d78eb3e8bcd3e4c6ab648e3c314e51f403494c46712983&success=true
```

## Exchange code for access_token

Generate bearer token to exchange it for `access_token`.

JWT token example payload:

```json
    {
        "code_verifier": "2c20SN8woEyBTbK9aR98ecJmGh6QUAuyIGp5esyDSk6",
        "client_id": "0jLwGICJEZQHxjieBiiq3kbSh9akSbNT_2gby1mba5niApxE3KqZqDkuEgjuBNITI",
        "code": "93de95bee0aa7591482bad4ba72b64e5d11eb1577c2c218f63ee18d7536c972a5bce8951c06682d2673839efa4ef679d5b179b47c37520de75d78eb3e8bcd3e4c6ab648e3c314e51f403494c46712983",
        "grant_type": "authorization_code",
        "nonce": "430mRzWkUozwLdLx5gwVNUXRnXRi8gsa",
        "redirect_uri": "https://api.test.com/callback",
        "timestamp": <current timestamp>
    }
```

Exchange token request example (as per [Exchanging for an access token](Token)):

```shell
curl -i -X POST \
   -H "Content-Type:application/json" \
   -H "Accept:application/json" \
   -H "Authorization:Bearer eyJhbGciOiJQUzUxMiIsInR5cCI6IkpXVCJ9.eyJjb2RlX3ZlcmlmaWVyIjoiMmMyMFNOOHdvRXlCVGJLOWFSOThlY0ptR2g2UVVBdXlJR3A1ZXN5RFNrNiIsImNsaWVudF9pZCI6IjBqTHdHSUNKRVpRSHhqaWVCaWlxM2tiU2g5YWtTYk5UX0xQZ2Q0SWVCdWVnckVKQnY3N1VFZmpMT0Y4Vm1EM0tlIiwiY29kZSI6IjkzZGU5NWJlZTBhYTc1OTE0ODJiYWQ0YmE3MmI2NGU1ZDExZWIxNTc3YzJjMjE4ZjYzZWUxOGQ3NTM2Yzk3MmE1YmNlODk1MWMwNjY4MmQyNjczODM5ZWZhNGVmNjc5ZDViMTc5YjQ3YzM3NTIwZGU3NWQ3OGViM2U4YmNkM2U0YzZhYjY0OGUzYzMxNGU1MWY0MDM0OTRjNDY3MTI5ODMiLCJncmFudF90eXBlIjoiYXV0aG9yaXphdGlvbl9jb2RlIiwibm9uY2UiOiI0MzBtUnpXa1VvendMZEx4NWd3Vk5VWFJuWFJpOGdzYSIsInJlZGlyZWN0X3VyaSI6Imh0dHBzOi8vYXBpLnRlc3QuY29tL2NhbGxiYWNrIiwidGltZXN0YW1wIjoxNjQwNzgxNTEzMDQ1fQ.gKa_HA5j9960J4HOXYH8E2FZg9GuWK1kRUdeN1abwREaLol4NJOyANw5xw04bvd0edcCKEx7Zm8PqInQzQC9av3twbLLbx3ne9PGjhIlpocGZcqUVexfzd2yaQ9vhKgfPWFE3Merv6usXyHD0Hhb6W8RTbg1M8oeaudSyb5PHuatv2eIa_UUu31mCAipUOj4z-W8Jm_JO333H5il3wvxR3J629NIoV52hefftDTEOFg6kjeYt_99upa7CjGESqu0Ldf0-c58naMvtGb9DoaMdTnwVR01JwjvZswQR2r0PLkB7zBwOUPwrqck5dJdYOuxGMX8CCC0vujbLfUFToAh7g" \
 'https://api.digi.me/v1.6/oauth/token'
 ```
 
 Exchange token response example:
 
 ```json
 {
    "token": "eyJhbGciOiJQUzUxMiIsImprdSI6Imh0dHBzOi8vYXBpLmRpZ2kubWUvdjEuNC9qd2tzL29hdXRoIiwia2lkIjoiaHR0cHM6Ly9kaWdpbWUtcHJvZC1rZXktdmF1bHQudmF1bHQuYXp1cmUubmV0L2tleXMvb2F1dGgvNmJhZmFkZTU2ODg0NDRlZjk0YzU5NzBjMjFiMjFiOTIiLCJ0eXAiOiJKV1QifQ.eyJhY2Nlc3NfdG9rZW4iOiJhNjhmMWYxMTI4MzQzMjQ4ZGYwNzMxYjM5MWNhOGYzMjYwMmE5MTMwY2Y5Y2EzYzYxNzMzNDBlNmI2NWYxODZiYmQzZjJlZWFiOTcxZGY1YWU4NGU5OTA5MWFiMjk0YmYwYjk2NjY4Mzc0NzRiYWRhMjY3ZThiNmViZTQ2ZjBhMmQzOTUxOGUzNzNjNmYzZDY0MmE1OWJjMTdlODY2YWE2IiwiY29uc2VudGlkIjoiNjI1ODE3YzI4MzI3MTg1NWYxYzMzMmYzNmYxODdlMmYiLCJleHBpcmVzX29uIjoxNjQwODY3OTMyLCJpZGVudGlmaWVyIjp7ImlkIjoiNzExZGQxODllYzM3NmNmNDNhNzA2NmFiOTc0YmJmOTYifSwicmVmcmVzaF90b2tlbiI6IjBhNzMwMjc2ODcyMTkwODc2MDkwZjM5YTJlNzgwODcxOTAyYTVhMmM3MWQxMTc3NGUwMjQ4ZGUzMzMwYjZiYTM3N2I2ZTgxMjY3OGM2YjA2ZDI0ODk3YTYzNjllNDRkYjA1OTYwNTI0ZWEyMDllMzVhMzhmZTVkM2I3ODgyMTVjZjhjMTIyNzFiMDU2ZDQzYmY4ZWNkNmUxY2Y5N2JiMTMiLCJ0b2tlbl90eXBlIjoiQmVhcmVyIn0.F3C5v1p9YVVfbmM7hfhSGc6zWPtJRMgcBgo65rJ6PhgDm1no7GJ887wK100Vfrg81udq-nCw5vI8AT08CtcyQj27MtADMJO8zpibFviNz8PdpELm-6fU4rT_T8lsbLp_jcKURSuYOClNYUvyf735fhCTPHpyzM81-KTf0gfq2nu5hJDUgIARZwNHHJXSS3uH7FQUengb81JtWal_pMUm02Fuf_t5pq_MaF_4lD52lJBI2rzrtGl4qbpw5vw0Bg-9GlT-wK2wxKvh_Kg8KnE3-pvd7d-s05OO65uOJbnFJGlVAGyv-_J_c9ZO4qUyhDUaUlqUnWHwVXnxz72SrZHP9Q"
}
 ```
 
 Decode `token` to obtain `access_token`.
 
 Decoded token example:
 
 ```json
 {
   "access_token":"a68f1f1128343248df0731b391ca8f32602a9130cf9ca3c6173340e6b65f186bbd3f2eeab971df5ae84e99091ab294bf0b9666837474bada267e8b6ebe46f0a2d39518e373c6f3d642a59bc17e866aa6",
   "consentid":"625817c283271855f1c332f36f187e2f",
   "expires_on":1640867932,
   "identifier":{
      "id":"711dd189ec376cf43a7066ab974bbf96"
   },
   "refresh_token":"0a730276872190876090f39a2e780871902a5a2c71d11774e0248de3330b6ba377b6e812678c6b06d24897a6369e44db05960524ea209e35a38fe5d3b788215cf8c12271b056d43bf8ecd6e1cf97bb13",
   "token_type":"Bearer"
}
 ```
 
 ## Get files list
 
 Use provided `session.key` to get files list. Until files are ready to be downloaded `pending` or `running` state is returned.
 
 Get files list request example (as per [List user files](Querying-Data#list-user-files)):
 
 ```shell
 curl -i -X GET \
   -H "Content-Type:application/json" \
   -H "Accept:application/json" \
 'https://api.digi.me/v1.6/permission-access/query/9GgNP2GMF9Avvedjb15FOjd3mw4NA4qj'
 ```
 
 Pending response payload example:
 
 ```json
   {
    "status": {
        "state": "pending"
    }
   }
 ```
 
 Running response payload example:
 
 ```json
   {
      "status": {
      "state": "running",
      "details": {
         "<accountId>": {
            "state": "<running|completed|partial>"
         }
            .
            .
            .
         }
      },
      "fileList": []
   }
 ```
 
 Running response payload (some files available) example:
 
 ```json
   {
     "status": {
       "state": "running",
       "details": {
         "<accountId>": {
           "state": "<running|completed|partial>"
         }
         .
         .
         .
       }
     },
     "fileList": [
       {
         "name": "18_1_4_1_7_D201704_0.json",
         "updated": 1545412397522
       }
     ]
   }
```

Completed response payload example:

```json
   {
     "status": {
       "state": "completed",
       "details": {
         "<accountId>": {
           "state": "completed"
         }
         .
         .
         .
       }
     },
     "fileList": [
       {
         "name": "18_1_4_1_7_D201704_0.json",
         "updated": 1545412397522
       },
       {
         "name": "18_1_4_1_2_D201806_0.json",
         "updated": 1545412333770
       }
     ]
   }
```

## Download file 

Use `GET /v1.6/permission-access/query/<sessionKey>/<fileName>` to download file (as per [Get file](Querying-Data#get-file))

Example: `GET /v1.6/permission-access/query/9GgNP2GMF9Avvedjb15FOjd3mw4NA4qj/18_1_4_1_2_D201806_0.json`

 ## Trigger data request

 In order to get latest subsequent data re-sync should be triggered. 
 
 Generate bearer token to initiate data request (as per [Sync](Sync)).
 
 JWT Example payload:
 
 ```json
     {
        "access_token": "a68f1f1128343248df0731b391ca8f32602a9130cf9ca3c6173340e6b65f186bbd3f2eeab971df5ae84e99091ab294bf0b9666837474bada267e8b6ebe46f0a2d39518e373c6f3d642a59bc17e866aa6",
        "client_id": <clientId>,
        "nonce": "j4imRzWcUoq7LdLx5gwVNUXRnXRi7g7e",
        "redirect_uri": "https://api.test.com/callback",
        "timestamp": <current timestamp>
    }
 ```
 
 Trigger data request example:
 
 ```shell
 curl -i -X POST \
   -H "Content-Type:application/json" \
   -H "Accept:application/json" \
   -H "Authorization:Bearer eyJhbGciOiJQUzUxMiIsInR5cCI6IkpXVCJ9.eyJhY2Nlc3NfdG9rZW4iOiJhNjhmMWYxMTI4MzQzMjQ4ZGYwNzMxYjM5MWNhOGYzMjYwMmE5MTMwY2Y5Y2EzYzYxNzMzNDBlNmI2NWYxODZiYmQzZjJlZWFiOTcxZGY1YWU4NGU5OTA5MWFiMjk0YmYwYjk2NjY4Mzc0NzRiYWRhMjY3ZThiNmViZTQ2ZjBhMmQzOTUxOGUzNzNjNmYzZDY0MmE1OWJjMTdlODY2YWE2IiwiY2xpZW50X2lkIjoiMGpMd0dJQ0pFWlFIeGppZUJpaXEza2JTaDlha1NiTlRfTFBnZDRJZUJ1ZWdyRUpCdjc3VUVmakxPRjhWbUQzS2UiLCJub25jZSI6Imo0aW1SeldjVW9xN0xkTHg1Z3dWTlVYUm5YUmk3ZzdlIiwicmVkaXJlY3RfdXJpIjoiaHR0cHM6Ly9hcGkudGVzdC5jb20vY2FsbGJhY2siLCJ0aW1lc3RhbXAiOjE2NDA3ODE5MzAzOTZ9.WtMBxw5LP-4h7YXCxKqLxYWBIzwZBfCVIqVgWoQGNPUGxiS7Qz6oQp6K884FJfy41lRtgciZajpm6f8_q4FoPPK4vnqZ_BMIAOPHMABG1g2xDpf87tNTKHfbI0aDZaFp-wSKgZ6xcYGDiwIRguyKTQeZh4-72w_izsTUMQ9s3g7YOAM7q1IArXBODE06i23ZsYLlNXxJSCSNmoh0oC40GSPh_cgTHxzj6mJpWeL3SScakCQt_UWh502agTASHAPIgwC66Sv6BN0e_mENLEYE_v2NeAtqkXlID6ybcMceMjLTda6hD7AZAtwvlFL-bP4Qfk-P9BnAnw6ScNR4JUOJIw" \
   -d \
'' \
 'https://api.digi.me/v1.6/permission-access/trigger'
 ```
 
 Trigger data request response payload example:
 
 ```json
 {
    "session": {
        "expiry": 1640785544117,
        "key": "9GgNP2GMF9Avvedjb15FOjd3mw4NA4qj"
    }
 }
 ```
