# Available Events
| Event Name | Format | Example |Description|
|-|-|-|-|
| FMC:RECEIVE_APPLICATION_RESULT | `ApplicationResult`|||
| FMC:VIEW_PAGE | `{pageName: string}`|`{"pageName": "prescreen/offer"}`||
| FMC:TIMEOUT_DSP | `{}`|`{}`||
| FMC:TIMEOUT_APPLICATION | `{}`|`{}`||
| FMC:SUBMIT_PRESCREEN_APPLICATION | `{}`|`{}`||
| FMC:SUBMIT_APPLICATION | `{}`|`{}`||
| FMC:OFFER_DECLINE |`{}`|`{}`||
| FMC:CANCEL_APPLICATION |`{}`|`{}`||
| FMC:APPLICATION_COMPLETED |`{}`|`{}`||
| FMC:ADD_TO_WALLET |`{}`|`{}`||
| **FMC:OFFER_RESPONSE** || ||
| FMC:OFFER_RESPONSE |`OfferResponseType`| `"YES"` ||
| FMC:OFFER_RESPONSE |`OfferResponseType`| `"NO"` ||
| FMC:OFFER_RESPONSE |`OfferResponseType`| `"NOT_ME"` ||
| FMC:OFFER_RESPONSE |`OfferResponseType`| `"ABANDONED"` ||
| FMC:OFFER_RESPONSE |`OfferResponseType`| `"PRESCREEN_NO"` ||
| event:ready || ||
| event:placements-generated || ||

# Models
## OfferResponseType
```ts
enum OfferResponseType {
  Yes = 'YES',
  No = 'NO',
  NotMe = 'NOT_ME',
  Abandoned = 'ABANDONED',
  PrescreenNo = 'PRESCREEN_NO',
}
```

## Application Result

```ts
interface ApplicationResult {
  result: ApplicationResultType;
  callId: string | null;
  status: number;
  message: string;
}
```

```ts
enum ApplicationResultType {
  Approved = 'APPROVED',
  Pending = 'PENDING',
  AccountExists = 'ACCOUNT_EXISTS',
  Error = 'ERROR',
}
```
