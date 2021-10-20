Login.Runtime contains all client requests for logging into the game.

# Messages:
- ReqLogin
- ReqGetClidesByFacebook
- ReqAllInOneLogin
- ReqAttachFacebook
- ReqAttachGamecenter
- ReqGetIdentity
- ReqAttachDeviceCintaToken
- ReqAttachGooglePlay
- ReqRecoverLogin
- ReqValidateAuthToken
- ReqAttachSupercellId
- ReqLoadSupercellId
- ReqGetLoginsByLookups
- ReqGetLoginsByClides
- ReqAttachSignInWithApple

## ReqLogin:
- LookupKeyType type
- string key
- string code
- string cinta
- string deviceModel
- string deviceName
- string os
- string name
- bool createIfNotExist

## ReqGetClidesByFacebook:
- LoginLookupTO[] logins

## ReqAllInOneLogin:
- string authenticationTicket
- string clide
- long expiryTime
- string cinta
- LoginConflict[] conflicts

## ReqAttachFacebook:
- string facebookId
- string accessToken
- string email
- string fullname

## ReqAttachGamecenter:
- string legacyGcid
- string fullname
- string deviceToken
- string deviceCinta

## ReqGetIdentity:
- LookupKeyType type
- string key
- string cinta

## ReqAttachDeviceCintaToken:
- string deviceCintaToken
- string deviceModel
- string deviceName
- string os
- string gcid
- string deviceToken
- string googlePlayId

## ReqAttachGooglePlay:
- string googlePlayUserId
- string fullname
- string deviceToken
- string deviceCinta

## ReqRecoverLogin:
- string recoveryCode

## ReqValidateAuthToken:
- GamecenterVerification gcVerification
- GooglePlayVerification googleVerification
- FacebookVerification fbVerification
- SignInWithAppleVerification signInWithAppleVerification

## ReqAttachSupercellId:
- string scidVerification

## ReqLoadSupercellId:
- empty

## ReqGetLoginsByLookups:
- string[] keys
- LookupKeyType keyType

## ReqGetLoginsByClides:
- string[] clides
- LookUpKeyType keyType

## ReqAttachSignInWithApple:
- string signInWithAppleId
- string fullname
- string deviceToken
- string deviceCinta