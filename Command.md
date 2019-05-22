# Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| createGermanIDCardNumber | blz=[12345];dob=[yymmdd];expire=[yymmdd]              | [optional: buffer name]                 | creates a random ID, configured with (optional) Behördenkennziffer, birthday and date of expire; use a buffer name to return value for external testmanagement                             |
| createIBAN      | country=[DE;AT];bank=[code]                   | [optional: buffer name]                 | create an IBAN with random digits, configured with Country; use a buffer name to return value for external testmanagement   |
| getBankfromIBAN | [IBAN]                            | [optional: buffer name]                 | return the Bank code of a given IBAN, validate first |
| getBICFromIBAN  | [IBAN]                            | [optional: buffer name]                 | return bank bic code of a given IBAN, validate first. German BIC only! |
| validateIBAN    | [IBAN]                            |                               | validate a given IBAN, IBAN can be plain string or pre-formatted        |
| getName         | name=f;gender=f;language=DE               | [optional: buffer name]       | generate a german, female first name |
| getName         | name=f;gender=m;language=GB               | [optional: buffer name]       | generate a british, male first name |
| getName         | name=l,language=DE               | [optional: buffer name]       | generate a german, last name |
