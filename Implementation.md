### Verification Plan
### Manual Verification

### 1.Public/Viewer Access:
Open the application without setting a wallet (or set an invalid/unauthorized wallet).

Ensure "ROLE: VIEWER" is displayed in the header.

Navigate to Datasets page:

Verify "+ Create New Version" button is GONE.

Verify "Approve" action icon is GONE or DISABLED.

### 2.Authorized Access (Contributor):

Set wallet to 0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266 (from .env).

Verify role is ADMIN or CONTRIBUTOR.

Verify "+ Create New Version" is VISIBLE.


### 3.Authorized Access (Auditor):

Set wallet to 0x70997970c51812dc3a010c7d01b50e0d17dc79c8.

Verify role is AUDITOR.

Verify "Approve" action is VISIBLE and ENABLED for pending datasets.
