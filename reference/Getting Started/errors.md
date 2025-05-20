---
title: Errors
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
DriveWealth uses standard HTTP response codes to indicate the success or failure of an API request.

-   Codes in the `200` range indicate success.
-   Codes in the `400` range indicate a failure given the information provided.
-   Codes in the `500`range indicate an error with the DriveWealth servers (very uncommon).

In the occurrence of `4xx` response code, DriveWealth will provide a JSON error code message that briefly explains the error.

Each API request has an associated request identifier. You can find this value in the response headers, under `dw-request-id`. You should log this identifier as you would any other API response.

# Error Code Reference Tables

## Account Errors

| Error Code | Error Response                             | Error Description                                                       |
|:-----------|:-------------------------------------------|:------------------------------------------------------------------------|
| **A010**   | _ACCOUNT_MISSING_PARAMETER_                | A required parameter is missing or invalid in the request body.         |
| **A011**   | _ACCOUNTID_MISSING_INVALID_                | A required accountID is missing or invalid.                             |
| **A012**   | _ACCOUNTNO_MISSING_INVALID_                | A required accountNo is missing or invalid.                             |
| **A013**   | _ACCOUNT_DATERANGE_MISSING_INVALID_        | A required date range is missing or invalid.                            |
| **A015**   | _ ACCOUNT_INVALID_USER_TYPE_               | The given type of account cannot be created for the given user.         |
| **A020**   | _ACCOUNT_BAD_COMBINATION_PARAMETER_        | One or more parameters in the given combination are missing or invalid. |
| **A035**   | _ACCOUNT_MISSING_USER_PARAMETER_           | Unable to create account due to missing field(s) on the user.           |
| **A044**   | _ACCOUNT_CASH_TRANSFER_INVALID_AMOUNT_     | The amount of the cash to be transferred is missing or invalid.         |
| **A045**   | _ACCOUNT_TRANSFER_MISSING_COMMENT_         | The `comment` of this transfer is missing.                              |
| **A047**   | _ACCOUNT_CASH_TRANSFER_INSUFFICIENT_FUNDS_ | There is insufficient cash in the account to complete a transfer.       |
| **A050**   | _ ACCOUNT_NOT_FOUND_                       | The account you were trying to retrieve was not found.                  |
| **A051**   | _ACCOUNT_RESTRICTED_                       | Account has been restricted.                                            | 
| **A055**   | _ ACCOUNT_INVALID_OPERATION_               | The requested operation cannot be performed on this account.            |
| **A062**   | _ACCOUNT_CASH_TRANSFER_FROM_FAILURE_       | Transferring cash from this account has failed.                         |
| **A063**   | _ACCOUNT_CASH_TRANSFER_TO_FAILURE_         | Transferring cash to this account has failed.                           |
| **A065**   | _ACCOUNT_CASH_TRANSFER_OUTSIDE_MMW_        | Transferring cash outside money movement window is not permitted.       |
| **A071**   | _ACCOUNT_NOT_HOUSE_ACCOUNT_                | The account is not a house account.                                     |
| **A072**   | _ACCOUNT_INVALID_RIA_                      | The user account does not belong to the given RIA.                      |
| **A100**   | _ACCOUNT_ERROR_                            | There was an error in retrieving the account.                           |

## ACAT Errors

(Automated Customer Account Transfer)

| Error Code | Error Response                    | Error Description                                        |
| :--------- | :-------------------------------- | :------------------------------------------------------- |
| **AC001**  | _ACATS_BAD_SYMBOL_REQUEST_        | ACATs Request rejected because Symbols are not available |
| **AC002**  | _ACATS_INPUT_INVALID_             | Input(s) invalid                                         |
| **AC003**  | _ACATS_REQUEST_ALREADY_SUBMITTED_ | Request has been already submitted.                      |

## Beneficiary Errors

| Error Code | Error Response                | Error Description                                      |
| :--------- | :---------------------------- | :----------------------------------------------------- |
| **B001**   | _BENEFICIARIES_ACCOUNT_ERROR_ | Beneficiaries account request failed.                  |
| **B050**   | _BOD_NOT_FOUND_               | Unable to generate BOD summary. Contact administrator. |

## Commission Errors

| Error Code | Error Response                | Error Description                                                                                   |
| :--------- | :---------------------------- | :-------------------------------------------------------------------------------------------------- |
| ** C010**  | _COMMISSION_NO_COMMISSION_ID_ | No commissions set for current BackOffice user. Contact administrator to get a commission schedule. |

## Document Errors

| Error Code | Error Response                  | Error Description                                                                                     |
| :--------- | :------------------------------ | :---------------------------------------------------------------------------------------------------- |
| **D001**   | _DOCUMENT_TOO_LARGE_            | Document is too large to upload. Please resize your document.                                         |
| **D011**   | _DOCUMENT_INVALID_CONTENT_TYPE_ | Content type not accepted.                                                                            |
| **D050**   | _DOCUMENT_NOT_FOUND_            | The document you were trying to retrieve was not found.                                               |
| **D100**   | _DOCUMENT_ERROR_                | There was an error in retrieving the document.                                                        |
| **D200**   | _DOCUMENT_APPROVED_             | Document has been Approved.                                                                           |
| **D201**   | _DOCUMENT_PENDING_              | Document approval is Pending.                                                                         |
| **D202**   | _DOCUMENT_REJECTED_             | Document has been Rejected.                                                                           |
| **D203**   | _DOCUMENT_NOT_SUBMITTED_        | Document has not been submitted for approval.                                                         |
| **D204**   | _DOCUMENT_UPLOAD_DENIED_        | User does not have permission to upload Document. Please check your User Status for more information. |
| **D205**   | _DOCUMENT_UNKNOWN_              | Document is unknown.                                                                                  |

## Request Errors

| Error Code | Error Response                     | Error Description                                                              |
| :--------- | :--------------------------------- | :----------------------------------------------------------------------------- |
| **E005**   | _STALE_REQUEST_                    | Request date header too old.                                                   |
| **E006**   | _FUTURE_REQUEST_                   | Request date header is in the future.                                          |
| **E010**   | _NO_REQUEST_BODY_                  | No request body provided.                                                      |
| **E015**   | _UNSUPPORTED_FORMAT_               | Unsupported Format.                                                            |
| **E020**   | _DUPLICATE_VALUE_                  | Value Exists Already.                                                          |
| **E025**   | _BAD_REQUEST_                      | Invalid or badly formatted request.                                            |
| **E030**   | _BAD_MISSING_PARAMETERS_URL_       | Invalid or missing parameters in the request URL.                              |
| **E031**   | _BAD_MISSING_PARAMETERS_URL_BODY _ | Invalid or missing parameters in the request URL or body.                      |
| **E032**   | _BAD_MISSING_PARAMETERS_BODY_      | Invalid or missing parameters in the request body.                             |
| **E033**   | _INVALID_PARAMETER_BODY_           | Invalid parameter in message body.                                             |
| **E035**   | _INVALID_ACTION_BODY_              | Invalid action in message body.                                                |
| **E040**   | _BAD_COMBINATION_PARAMETERS_URL_   | A combination of two or more parameters in the URL is missing or invalid.      |
| **E050**   | _NOT_FOUND_                        | The resource you were trying to retrieve was not found.                        |
| **E075**   | _DUPLICATE_REQUEST_                | The action you are trying to perform is a duplicate.                           |
| **E090**   | _REQUIRED_PARAMETER_MISSING_       | A required parameter needed to maintain state is missing.                      |
| **E099**   | _ERROR_UNKNOWN_                    | Oops! Something went wrong in processing your request. Please contact support. |
| **E100**   | _ERROR_                            | There was an error in processing your request.                                 |
| **E101**   | _ERROR_IDEMPOTENT_REQUEST_RETRY_   | Maximum retry attempt limit of 5 has been reached. Please contact support.     |

## Header Errors

| Error Code | Error Response                                     | Error Description                                                                    |
| :--------- | :------------------------------------------------- | :----------------------------------------------------------------------------------- |
| **H050**   | _HEADER_APP_KEY_NOT_FOUND_                         | Client App Key header not found. Contact tech support if you do not have an app key. |
| **H055**   | _HEADER_APP_KEY_INVALID_                           | Client App Key header invalid. Contact tech support.                                 |
| **H060**   | _HEADER_AUTH_TOKEN_NOT_FOUND_                      | Auth token header not found. Log in first to obtain an auth token.                   |
| **H065**   | _HEADER_AUTH_TOKEN_INVALID_                        | Invalid auth token header. If problem persists, try re-log in.                       |
| **H070**   | _HEADER_DW_CUSTOMER_NOT_FOUND_                     | DW custom userID header not found. This header is required for this operation.       |
| **H075**   | _HEADER_DW_CUSTOMER_ACCOUNT_NOT_FOUND_             | DW custom accountID header not found. This header is required for this operation.    |
| **H080**   | _HEADER_BEARER_TOKEN_ALGORITHM_MISSING_INVALID_    | Algorithm in bearer token is missing/invalid.                                        |
| **H081**   | _HEADER_BEARER_TOKEN_ISSUER_MISSING_INVALID_       | Issuer in bearer token is missing/invalid.                                           |
| **H082**   | _HEADER_BEARER_TOKEN_ENVIRONMENTS_MISSING_INVALID_ | Allowed environments in bearer token are missing/invalid.                            |
| **H085**   | _HEADER_BEARER_TOKEN_WEB_KEY_NOT_FOUND_            | Unable to retrieve web key from token key ID.                                        |
| **H090**   | _HEADER_BEARER_TOKEN_INVALID_                      | Bearer token is invalid.                                                             |
| **H100**   | _HEADER_BEARER_TOKEN_ERROR_                        | Bearer token error. Contact tech support.                                            |

## Instrument Errors

| Error Code | Error Response                     | Error Description                                            |
| :--------- | :--------------------------------- | :----------------------------------------------------------- |
| **I010**   | _INSTRUMENT_INVALID_TRADE_STATUS_  | Invalid trade status.                                        |
| **I011**   | _INSTRUMENT_INVALID_EXCHANGE_ID_   | Invalid exchangeID.                                          |
| **I012**   | _INSTRUMENT_INVALID_TYPE_          | Invalid instrument type.                                     |
| **I013**   | _INSTRUMENT_INVALID_ORDER_SIZE_    | Invalid order size(min/max/step).                            |
| **I014**   | _INSTRUMENT_MISSING_SYMBOL_        | Symbol is required when updating the instrument image.       |
| **I015**   | _INSTRUMENT_UPDATE_FORBIDDEN_      | Some fields of an instrument can not be updated.             |
| **I016**   | _INSTRUMENT_GROUP_INVALID_TYPE_    | Invalid instrument group type.                               |
| **I017**   | _INSTRUMENT_GROUP_INVALID_STATUS_  | Invalid instrument group status.                             |
| **I018**   | _INSTRUMENT_GROUP_INVALID_ID_      | Invalid instrument group ID.                                 |
| **I019**   | _INSTRUMENT_GROUP_INVALID_SYMBOLS_ | Invalid symbol(s) in the request body.                       |
| **I050**   | _INSTRUMENT_NOT_FOUND_             | The instrument(s) you were trying to retrieve was not found. |

## Idempotency Errors

| Error Code | Error Response                   | Error Description                                                                 |
| :--------- | :------------------------------- | :-------------------------------------------------------------------------------- |
| **IK010**  | _IDEMPOTENCY_KEY_INVALID_LENGTH_ | Idempotency Key too short. Must be at least 16 characters.                        |
| **IK025**  | _IDEMPOTENCY_KEY_BAD_TOKEN_      | Error in processing idempotency request token. Contact support.                   |
| **IK075**  | _IDEMPOTENCY_KEY_RESPONSE_ERROR_ | Something went wrong in retrieving cached response. Aborting with error response. |

## Bank Account Errors

| Error Code | Error Response                     | Error Description                                                                   |
| :--------- | :--------------------------------- | :---------------------------------------------------------------------------------- |
| **K050**   | _BANK_ACCOUNT_NOT_FOUND_           | Bank account temporarily disabled or not found. Contact customer support.           |
| **K075**   | _BANK_ACCOUNT_INVALID_             | Invalid bank account for this operation. Contact customer support if this persists. |
| **K100**   | _BANK_ACCOUNT_ERROR_               | Bank account error.                                                                 |
| **K110**   | _BANK_ACCOUNT_INVALID_PLAID_TOKEN_ | Plaid processor token provided is invalid.                                          |

## Login Errors

| Error Code | Error Response                 | Error Description                                                                       |
| :--------- | :----------------------------- | :-------------------------------------------------------------------------------------- |
| **L010**   | _LOGIN_2FA_MISSING_            | Missing Two Factor Authentication information.                                          |
| **L011**   | _LOGIN_2FA_TYPE_SELECTION_     | Missing or invalid 2FA type selection.                                                  |
| **L015**   | _LOGIN_PHONE_NUMBER_NOT_VALID_ | Phone number format not recognized. Use email verification or contact customer support. |
| **L019**   | _LOGIN_MISSING_TEMP_CODE_      | Missing temp code. Provide a valid temp code issued at log in.                          |
| **L020**   | _LOGIN_INVALID_TEMP_CODE_      | Invalid temp code. Please log in again.                                                 |
| **L022**   | _LOGIN_NULL_TEMP_CODE_         | Temp code has already been used or was never issued. Please log in again.               |
| **L024**   | _LOGIN_NO_HEARTBEAT_           | Auth Token expired due to inactivity. Please log in again.                              |
| **L025**   | _LOGIN_EXPIRED_                | Auth Token expired. Please log in Again.                                                |
| **L050**   | _LOGIN_INVALID_                | Invalid Credentials.                                                                    |
| **L065**   | _LOGIN_INVALID_TOKEN_          | Invalid auth token. Please log in again.                                                |
| **L070**   | _LOGIN_2FA_REQUIRED_           | Two factor authentication required for login. Re-login via 2FA.                         |
| **L075**   | _LOGIN_LOGGED_OUT_             | User already logged out. Please log in again.                                           |
| **L090**   | _LOGIN_AUTH_FAILURE_           | Something went wrong in trying to retrieve your auth token. Please log in again.        |
| **L100**   | _LOGIN_FAILURE_                | Login Failure.                                                                          |

## Managed Account Errors

| Error Code | Error Response                          | Error Description                                                 |
| :--------- | :-------------------------------------- | :---------------------------------------------------------------- |
| **M010**   | _MANAGED_ACCOUNT_INVALID_               | The riaID is not valid or not active.                             |
| **M011**   | _MANAGED_ACCOUNT_CLIENT_INVALID_        | The accountID/accountNo does not belong to the master account.    |
| **M012**   | _MANAGED_ACCOUNT_INVALID_CASH_TRANSFER_ | The riaID is not valid for transferring cash from/to sub account. |
| **M013**   | _MANAGED_ACCOUNT_INACTIVE_ACCOUNT_      | The account is NOT active.                                        |

## Instant Funding Errors

| Error Code | Error Response                       | Error Description                                                    |
| :--------- | :----------------------------------- | :------------------------------------------------------------------- |
| **N010**   | _INSTANT_FUNDING_NO_ACCOUNT_         | Instant funding account not set. Contact administrator.              |
| **N015**   | _INSTANT_FUNDING_EXISTING_ACCOUNT_   | Instant funding account already exists. Contact administrator.       |
| **N020**   | _INSTANT_FUNDING_ACCOUNT_INACTIVE_   | Instant funding account is disabled. Contact administrator.          |
| **N030**   | _INSTANT_FUNDING_INVALID_AMOUNT_     | Invalid amount for deposit.                                          |
| **N050**   | _INSTANT_FUNDING_NO_FUNDS_           | Instant funding threshold reached. Contact administrator.            |
| **N050**   | _INSTANT_FUNDING_INSUFFICIENT_FUNDS_ | Insufficient funds in IFA account. Contact administrator.            |
| **N060**   | _FUND_INVALID_FUND_TYPE_             | Invalid fund type.                                                   |
| **N100**   | _INSTANT_FUNDING_ERROR_              | There was an error in processing the instant money movement request. |

## Order Errors

| Error Code | Error Response                     | Error Description                                                                     |
| :--------- | :--------------------------------- | :------------------------------------------------------------------------------------ |
| **O005**   | _ORDER_INVALID_ORDER_TYPE_         | Invalid order type.                                                                   |
| **O006**   | _ORDER_INVALID_ORDER_SIDE_         | Invalid order side.                                                                   |
| **O010**   | _ORDER_INVALID_STOP_REQUEST_       | Incomplete stop order. One or more parameters may be missing or invalid.              |
| **O011**   | _ORDER_INVALID_LIMIT_REQUEST_      | Incomplete limit order. One or more parameters may be missing or invalid.             |
| **O012**   | _ORDER_INVALID_MARKET_REQUEST_     | Invalid market order. One or more parameters may be missing or invalid.               |
| **O015**   | _ORDER_EITHER_QTY_OR_CASH_         | Invalid order. Enter one from amount OR order quantity.                               |
| **O016**   | _ORDER_INVALID_ORDER_METHOD_       | Invalid order method.                                                                 |
| **O017**   | _ORDER_INVALID_MIT_REQUEST_        | Incomplete `marketIfTouched` order. One or more parameters may be missing or invalid. |
| **O018**   | _ORDER_INVALID_TIF_REQUEST_        | Invalid Time In Force. One or more parameters may be missing or invalid.              |
| **O019**   | _ORDER_INVALID_EXPIRATION_REQUEST_ | Invalid order expiration. One or more parameters may be missing or invalid.           |
| **O050**   | _ORDER_NOT_FOUND_                  | Requested order resource was not found.                                               |
| **O098**   | _ORDER_ACCOUNT_ERROR_              | Orders can only be placed on open accounts.                                           |
| **O099**   | _ORDER_ERROR_                      | There was an error processing your order.                                             |
| **O123**   | _ORDER_EXPIRED_                    | The order has expired.                                                                |
| **O124**   | _DIVIDENDS_                        | The corporate action was canceled, specifically dividends.                            |

## Permissions Errors

| Error Code | Error Response                               | Error Description                                                                                               |
| :--------- | :------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **P020**   | _PERMISSIONS_NO_PERMISSIONS_                 | No permissions have been assigned to this user. Contact your administrator.                                     |
| **P045**   | _PERMISSIONS_GROUP_ID_NOT_FOUND_             | There was an error retrieving your permission group. If problem persists, contact your administrator.           |
| **P050**   | _PERMISSION_NOT_FOUND_                       | Requested/assigned permission not found. Contact your administrator.                                            |
| **P075**   | _PERMISSIONS_UNAUTHORIZED_                   | User does not have permissions to perform this operation. Contact your administrator.                           |
| **P087**   | _PERMISSIONS_RESOURCE_PARENTIB_NOT_ASSIGNED_ | No parentIB assigned to the resource entity. Contact your administrator.                                        |
| **P088**   | _PERMISSIONS_BO_PARENTIB_NOT_ASSIGNED_       | No parentIB assigned to the back office user. Contact your administrator.                                       |
| **P090**   | _PERMISSIONS_PARENTIB_NO_MATCH_              | The operator user and the operated resource do not belong to the same organization. Contact your administrator. |

## Reports Errors

| Error Code | Error Response        | Error Description                                                       |
| :--------- | :-------------------- | :---------------------------------------------------------------------- |
| **R010**   | _REPORT_INVALID_DATE_ | Invalid date.There are no reports available for the date(s) provided.   |
| **R011**   | _REPORT_FUTURE_DATE_  | Date in future.There are no reports available for the date(s) provided. |

## Records Errors

| Error Code | Error Response            | Error Description                                                                      |
| :--------- | :------------------------ | :------------------------------------------------------------------------------------- |
| **S100**   | _SEARCH_NO_RECORDS_FOUND_ | No records were found for the given search criteria. Modify your search and try again. |

## Product Errors

| Error Code | Error Response                    | Error Description                                      |
| :--------- | :-------------------------------- | :----------------------------------------------------- |
| **T010**   | _PRODUCT_RIA_ID_INVALID_MISSING_  | The riaID of product is missing or invalid.            |
| **T011**   | _PRODUCT_TYPE_INVALID_MISSING_    | A required type of product is missing or invalid.      |
| **T012**   | _PRODUCT_FUND_ID_INVALID_MISSING_ | A required fundID of product is missing or invalid.    |
| **T013**   | _PRODUCT_OVERWEIGHT_ERROR_        | A total weight of product is over 100%.                |
| **P050**   | _PRODUCT_NOT_FOUND_               | The product you were trying to retrieve was not found. |

## Quotes Errors

| Error Code | Error Response     | Error Description                                       |
| :--------- | :----------------- | :------------------------------------------------------ |
| **Q050**   | _QUOTES_NOT_FOUND_ | The quote you were trying to retrieve is not available. |
| **Q100**   | _QUOTES_ERROR_     | There was an error in retrieving quotes.                |

## User Errors

| Error Code | Error Response                       | Error Description                                                                              |
| :--------- | :----------------------------------- | :--------------------------------------------------------------------------------------------- |
| **U010**   | _USERNAME_NOT_UNIQUE_                | The username already exists.                                                                   |
| **U025**   | _USER_INVALID_MISSING_PARAMETER_     | Invalid or missing required parameter on the user. Refer to the API documentation for details. |
| **U040**   | _USER_INFO_DOCUMENT_MISSING_         | A required document for the specified user or account type is missing incomplete.              |
| **U045**   | _USER_NO_KYC_                        | The user is not in the KYC Queue.                                                              |
| **U050**   | _USER_NOT_FOUND_                     | The user you were trying to retrieve was not found. Please check the User ID and try again.    |
| **U060**   | _USER_NO_PARENTIB_SET_               | User does not have a parentIB set. Contact your administrator.                                 |
| **U062**   | _USER_INVALID_PARENTIB_SET_          | Unable to find parentIB associated with the user. Contact your administrator.                  |
| **U064**   | _USER_NO_REFERRER_PARENTIB_SET_      | Referrer does not have a parentIB set. Contact your administrator.                             |
| **U065**   | _USER_INVALID_REFERRER_PARENTIB_SET_ | Unable to find parentIB associated with the referrer. Contact your administrator.              |
| **U070**   | _USER_NO_PRIVILEGES_                 | User does not have permissions to access this information. Contact your administrator.         |
| **U072**   | _USER_NO_ACCESS_                     | User is not allowed to access this resource.                                                   |
| **U075**   | _USER_UNABLE_RETRIEVE_               | Unable to validate the user associated with the log in information.                            |
| **U080**   | _USER_INVALID_ID_NO_                 | The specified identification value is not appropriate for the specified Citizenship.           |
| **U090**   | _USER_MISSING_INFORMATION_           | User is missing required information to process this request.                                  |
| **U100**   | _USER_ERROR_                         | There was an error in retrieving the user.                                                     |
| **U101**   | _USER_ERROR_                         | User's info has not been submitted for KYC.                                                    |
| **U102**   | _USER_PENDING_                       | User's info required.                                                                          |
| **U103**   | _USER_KYC_PENDING_                   | KYC verification failed.                                                                       |
| **U104**   | _USER_INFO_REQUIRED_                 | User is waiting for approval.                                                                  |
| **U105**   | _USER_REJECTED_                      | There was an error in processing the deposit request.                                          |
| **U106**   | _USER_PENDING_APPROVAL_              | User is waiting for approval.                                                                  |

## Payment Errors

| Error Code | Error Response                         | Error Description                                         |
| :--------- | :------------------------------------- | :-------------------------------------------------------- |
| **Y025**   | _PAYMENT_NOT_ALLOWED_                  | Unable to initiate/authorize payment.                     |
| **Y044**   | _PAYMENT_DEPOSIT_AMOUNT_BELOW_MINIMUM_ | Deposit does not meet the required minimum amount.        |
| **Y050**   | _PAYMENT_REDEMPTION_NOT_FOUND_         | The redemption you were trying to retrieve was not found. |
| **Y051**   | _PAYMENT_DEPOSIT_NOT_FOUND_            | The deposit you were trying to retrieve was not found.    |
| **Y060**   | _PAYMENT_RECURRING_DETAILS_NOT_FOUND_  | The recurring deposit details were not found.             |
| **Y075**   | _PAYMENT_INSUFFICIENT_BALANCE_         | The redemption amount is more than the cash available.    |
| **Y099**   | _PAYMENT_DEPOSIT_ERROR_                | The redemption you were trying to retrieve was not found. |

## KYC Document Errors

| Error Code | Error Response             | Error Description                                                                                                                                                      |
| ---------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **K001**   | _AGE_VALIDATION_           | The age calculated from the documents date of birth point is greater than or equal to the minimum accepted age set at the account level                                |
| **K002**   | _POOR_PHOTO_QUALITY_       | "Poor photo quality. ID may be too dark, damaged, blurry, cut off, or have a glare"                                                                                    |
| **K003**   | _POOR_DOC_QUALITY_         | "Abnormal document quality. ID may have obscured data points, obscured security features, a corner removed, punctures, or watermarks obscured by digital text overlay" |
| **K004**   | _SUSPECTED_DOCUMENT_FRAUD_ | Tampering and forgery found on the document                                                                                                                            |
| **K005**   | _INCORRECT_SIDE_           | The incorrect side of the document had been uploaded. Choose the correct side of the document and re-upload                                                            |
| **K006**   | _NO_DOC_IN_IMAGE_          | "No document was found in the image, or there is a blank image"                                                                                                        |
| **K007**   | _TWO_DOCS_UPLOADED_        | Two different documents were submitted as the same document type                                                                                                       |
| **K008**   | _EXPIRED_DOCUMENT_         | Document is expired or invalid format of expiry date                                                                                                                   |
| **K009**   | _MISSING_BACK_             | The back of the document is missing                                                                                                                                    |
| **K010**   | UNSUPPORTED_DOCUMENT       | Document is not supported                                                                                                                                              |
| **K011**   | _DOB_NOT_MATCH_ON_DOC_     | The DOB listed on the customer’s ID is not the same DOB listed on the customer’s application                                                                           |
| **K012**   | _NAME_NOT_MATCH_ON_DOC_    | The Name on the the customer’s ID is not the same Name listed on the customer’s application                                                                            |
| **K050**   | _INVALID_DOCUMENT_         | Unable to process your document. File is corrupted and can't be opened.                                                                                                |

## KYC Non-Document Errors

| Error Code | Error Response          | Error Description                                                                                                                                |
| ---------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **K101**   | _ADDRESS_NOT_MATCH_     | No match found for address or invalid format in address                                                                                          |
| **K102**   | _SSN_NOT_MATCH_         | No match found for Social Security Number                                                                                                        |
| **K103**   | _DOB_NOT_MATCH_         | No match found for Date of Birth                                                                                                                 |
| **K104**   | _NAME_NOT_MATCH_        | No match found for firstName / lastName or invalid characters found                                                                              |
| **K106**   | _SANCTION_WATCHLIST_    | User is under sanction watch list                                                                                                                |
| **K107**   | _SANCTION_OFAC_         | User is found in OFAC SDN list                                                                                                                   |
| **K108**   | _INVALID_PHONE_NUMBER_  | The phone number listed on the customer’s application is not a valid number of digits for a phone number                                         |
| **K109**   | _INVALID_EMAIL_ADDRESS_ | The emailID listed on the customer’s application is not valid or unable to verify in watch list.                                                 |
| **K110**   | _INVALID_NAME_TOO_LONG_ | The first name or last name listed on the customer's application is not valid. First name or last name should not be greater than 36 characters. |
| **K111**   | _UNSUPPORTED_COUNTRY_   | The KYC is not supported in the country.                                                                                                         |
| **K801**   | _AGED_ACCOUNT_          | KYC is not verified by user within 30 days                                                                                                       |
| **K802**   | _ACCOUNT_INTEGRITY_     | Account information provided may not be legitimate and/or is being used by multiple account holders                                              |
| **U999**   | _UNKNOWN_               | Unrecognized error                                                                                                                               |


## Bars Errors

| Error Code | Error Response                                     | Error Description                                                                             |
| :--------- | :------------------------------------------------- | :------------------------------------------------------------------------------------------   |
| **B100**   | _INVALID_REQUEST_FOR_DAILY_BARS_                   | The number of bars requested has exceeded the maximum allowed of 10 Years for Daily bars.     |
| **B100**   | _INVALID_REQUEST_FOR_ONE_MINUTE_BARS_              | The number of bars requested has exceeded the maximum allowed of 1 Month for 1 minute bars.   |
| **B100**   | _INVALID_REQUEST_FOR_FIVE_MINUTES_BARS_            | The number of bars requested has exceeded the maximum allowed of 2 Months for 5 minutes bars. |
| **B100**   | _INVALID_REQUEST_FOR_THIRTY_MINUTES_BARS_          | The number of bars requested has exceeded the maximum allowed of 1 Year for 30 minutes bars.  |
| **B100**   | _INVALID_REQUEST_FOR_ONE_HOUR_BARS_                | The number of bars requested has exceeded the maximum allowed of 2 Years for 1 hour bars.     |
| **B100**   | _INVALID_REQUEST_FOR_WEEKLY_BARS_                  | The number of bars requested has exceeded the maximum allowed of 20 Years for Weekly bars.    |
| **OT002**  | _ONE_TICK_BARS_REQUEST_EXCEEDED_                   | The Number of Bars request has exceeded the maximum allowed Bars.                             |
| **OT003**  | _OTHER_ONE_TICK_ERRORS_                            | Unable to retrieve bars data.                                                                 |


## Asset Transfer Errors

| Error Code | Error Response                  | Error Description                                                        |
|:-----------|:--------------------------------|:-------------------------------------------------------------------------|
| **T003**   | _ASSETS_TRANSFER_NEGATIVE_CASH_ | Assets Transfer cannot initiate because of negative cash in the account. |
| **T004**   | _ASSETS_TRANSFER_REJECTED_      | Assets Transfer cannot initiate.                                         |
| **T005**   | _ASSETS_TRANSFER_UNAUTHORIZED_  | Unauthorized to initiate Assets Transfer.                                |