# New-RandomPassword

## Parameters

| Parameter | DataType | Description | Default Value |
| --- | --- | --- |--- |
| **minLength** | int | The minimum length for the generated password | 12 |
| **maxLength** | int | The maximum length for the generated password | 12 |
| **nonAlphaChars** | int | The number of non-Alphabet characters to include | 3 |
| **AsSecureString** | Switch | Indicates if the returned value must be a SecureString | |
| **ClipBoard** | Switch | Copies the cleartext value of the password in the clipboard | | 

## Description

This function creates a new random password.
This function comes from [https://adamtheautomator.com/powershell-random-password/](https://adamtheautomator.com/powershell-random-password/)

## Examples

### Example 1

Generates a new random password as a secure string

```powershell
New-RandomPassword -AsSecureString
```

### Example 2

Generates a new random password as a secure string and adds the cleartext value in the clipboard

```powershell
New-RandomPassword -AsSecureString -ClipBoard
```
