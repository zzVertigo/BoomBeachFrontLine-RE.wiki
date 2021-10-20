# Messages:
- RespLogin
- RespAllInOneLogin
- RespGetClidesByFacebook
- RespAttachFacebook
- RespAttachGameCenter
- RespGetIdentity
- RespAttachDeviceCintaToken
- RespAttachGooglePlay
- RespRecoverLogin
- RespValidateAuthToken
- RespAttachSupercellId
- RespGetLoginsByLookups
- RespGetLoginsByClides
- RespAttachSignInWithApple

## RespLogin:
- string authenticationToken
- string clide
- long expiryTime
- string cinta

## RespGetClidesByFacebook:
- FacebookClideTO[] clides

## RespAllInOneLogin:
- string authenticationTicket
- string clide
- long expiryTime
- string cinta
- LoginConflict[] conflicts

## RespAttachFacebook:
- empty

## RespAttachGamecenter:
- string attachedName

## RespGetIdentity:
- IdentityTO uid

## RespAttachDeviceCintaToken:
- empty

## RespAttachGooglePlay:
- string attachedName

## RespRecoverLogin:
- string cinta

## RespValidateAuthToken:
- ValidationResult result

## RespAttachSupercellId:
- empty

## RespLoadSupercellId:
- string accountJWT
- string scid

## RespGetLoginsByLookups:
- SignedMessage logins

## RespGetLoginsByClides:
- LoginLookupTO[] logins

## RespAttachSignInWithApple:
- empty