The **Signup Page** controls and manages the state for all signup components (cards) used. Uses a **formData** object to keep states names consistent across next/previous switches. The user is saved once they reach the UserInvite Page, until then, their data is stored only in state. After the invites are sent (if any) they are added to the recorded in the invitee's profile. 

## UserReg
### Fields & Validation
Email
* using regex to check email ` /^\w+@[a-zA-Z_]+?\.[a-zA-Z]{2,3}$/`

Password
* 8 characters long & matches confirmed password.


## UserInfo


## UserDelivery
## UserPaymentInfo
## UserInvites
## UserComplete

