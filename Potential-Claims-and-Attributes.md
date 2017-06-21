# Top Candidate Identity Attributes
* Postal address:
* Email address: 
* Mobile phone: 
 
# Top Candidate Verified Claims
* Verification of Employment: CU as employer (encapsulating [1005](https://www.fanniemae.com/content/guide_form/1005.pdf))
* Verification of Deposits: CU checking/saving account (encapsulating [1006](https://www.fanniemae.com/content/guide_form/1006.pdf))
* Verification of Insurance: CU as insurer (encapsulating [B-2-01](https://www.fanniemae.com/content/guide/servicing/b/2/01.html#Evidencing.20Acceptable.20Property.20Insurance), [B-4-02](https://www.fanniemae.com/content/guide/servicing/b/4/02.html) etc)
* DCU FICO Score: CU as checking account provider: https://www.dcu.org/account-services/FICO.html
 
# Other Candidate Attributes and Claims
* Member number: CU Member #
* Legal name: KYC verified legal name of CU Member
* Social Security Number: KYC verified SSN of CU Member
 
# Potential New Types of Attributes and Claims
* Public key: Any Member's verified public (eg, [this](http://pgp.mit.edu/pks/lookup?op=get&search=0x968210A82FF33E21))
* Social profile: Member’s verified Twitter, Facebook, LinkedIn, etc profile(s)
* Crypto address: Member's verified Public Blockchain (eg [this](https://blockchain.info/address/1K3NvcuZzVTueHW1qhkG2Cm3viRkh2EXJp) or [this](https://ethdb.io/account/0x84a90e21d9d02e30ddcea56d618aa75ba90331ff), [Keybase](https://keybase.io/civics),  [OneName](https://onename.com/dazza), etc address or profile


---

# Possible Format


## First Example

https://github.com/anvilresearch/jose/blob/master/examples/KS256-JWD-Sign.js

## Second 

```
{
  "payload": {
    "iss": "https://example.com",
    "exp": 123456789,
    "iat": 123456789
  },
  "signatures": [
    {
      "protected": {
        "typ": "JWS",
        "alg": "KS256"
      },
      "signature": "MEYCIQCkoMXTCTI9FIj4Cl_yOkbjlqrjpErs3lkapPJfgRPwYgIhAPzjOnWNW0MV5NQitHCkaows8Oy5pA1N1nJLHIAtlQhV"
    }
  ]
}
```


# Content of Example Verified Employment Claim

* Note: This is an unsettled area still and there is not yet consensus on the process and format or other aspects of verified claims.  

Verification of Employment

* "Consent of Employee" 
  * "Signature of the Subject"
  * "Date of Subject's Signature"

* "Name & address of Employer"

* "Start/End Dates of Employment"

* "Signature of Employer"

* "Date of Employer's Signature"

