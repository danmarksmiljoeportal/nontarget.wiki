Access to the Non-target API is controlled through **Danmarks Miljøportal's user-management system**. Access is given to **organisations**, identified by their **CVR number**, and each organisation is given one or more **roles**.

## Roles

| Role | Who | Can do |
|---|---|---|
| **Data Owner** | The organisation responsible for a case | Create, update and delete its own **cases**. Decide which organisations may contribute data to the case. Make a case public or private. |
| **Data Contributor** | Laboratories and data processors | Create, update and delete **samples, runs, processed data, sample compounds and files** on cases where the organisation is a data contributor. |
| **Administrator** | Danmarks Miljøportal | Maintain the structured lists (master data). Delete any case. |

An organisation can have both the Data Owner and the Data Contributor role, for example a lab that creates its own cases and uploads its own data.

## Ownership and contributors

- When a case is created, the **owner** is set automatically to the CVR of the organisation that created it.
- The owner chooses the **data contributors** for the case, as a list of CVR numbers. This can be set when the case is created, and changed later.
- Only organisations on the contributor list can add, change or delete data below the case. This also applies to the owner: to add data to its own case, the owner must add its own CVR as a contributor and have the Data Contributor role.
- Deleting a case also deletes everything below it, including uploaded files.

## Who can read data

| Case is... | Who can read the case and everything below it |
|---|---|
| **Public** | Everyone, also without logging in |
| **Private** | The owner and the data contributors of the case |

Lists of cases (`GET /cases`) return the public cases plus the private cases the organisation owns or contributes to.

## Getting access

Access is requested from [support@miljoeportal.dk](mailto:support@miljoeportal.dk). For details on how to request access, the technical role names, and how to authenticate against the API, see [Authentication & Access](Authentication-&-Access).
