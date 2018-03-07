# Record Unlocker + Token Generator
This feature grants permission to valid user to modify locked transactions.

## STEPS
* Open the Voucher to unlock
* Press `CTRL+F8` to open the **Record Unlocker**
* Copy the `Request Token`
* Open the **Token Generator** App
  * Enter the password provided for Super Admin user
  * Paste the `Request Token` from **Record Unlocker** to the `Enter Key From Authenticator` field of **Token Generator**
  * Press `Generate`
  * Copy the `Expiring Token`
* Paste the `Expiring Token` from the **Token Generator** to the `Response Token` of the **Record Unlocker**
* Provide valid `Reason` why the modification is necessary
* Press `Validate`. If valid, the Voucher will be unlocked. Take note that moving to another record will lock the voucher. You may need to repeat the steps in order to unlock it again.

