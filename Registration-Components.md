The **Signup Page** controls and manages the state for all signup components (cards) used. Uses a **formData** object to keep states names consistent across next/previous switches. The user is saved once they reach the UserInvite Page, until then, their data is stored only in state. After the invites are sent (if any) they are added to the recorded in the invitee's profile. 

## UserReg
### Fields & Validation
Email
* using regex to check email ` /^\w+@[a-zA-Z_]+?\.[a-zA-Z]{2,3}$/`

Password
* 8 characters long & matches confirmed password.


## UserInfo
Name
*Not null

Role
*Not null

Restaurant Name
*Not null

Restaurant Type
*Not null

Phone Number
* Matched against the regex: `/^[+]?(1\-|1\s|1|\d{3}\-|\d{3}\s|)?((\(\d{3}\))|\d{3})(\-|\s)?(\d{3})(\-|\s)?(\d{4})$/g`

Company Address
* A valid Gmaps address from the list.

## UserDelivery
Delivery From & Delivery To Time
* Delivery From time has to be before the Delivery To time
* Default window set from 8am-5pm

Special Instructions (optional)

## UserPaymentInfo
* Requested Terms 
* Accounting Email -> email regex validation from above.
* CC OR EFT Payment method will switch the required fields.
* If CC then collect: 
* CC Number, -> Used a common regex for worldwide credit cards
* CC Name, -> Not null
* CC Expiry (month + year), -> Must be greater than the current date.
* CC CVC -> min + max 3 numbers.

## UserInvites
* Three Emails (optional) -> each is validated against email regex from above.


## UserComplete
* (Email to href="sales@coastlinemarket.com") if they click the contact sales button.

