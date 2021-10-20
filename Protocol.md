The game looks to be using an RPC protocol to communicate client and server data. The library utilized is Raksha (SpaceApe.Rpc and SpaceApe.Network both give this away)

# EndPointConfig(host, port name) contains two entries (Mock and LocalHost)
- EndPointConfig(host: "mock", port: 64, name: "mock");
- EndPointConfig(host: "127.0.0.1", port: 64, name: "local");

# BaseReq:
- int id
- ReqRepType type
- string authenticationTicket
- bool simulateProductionMode
- string appVersion
- long timestamp
- string deviceUUID

# BaseResp
- int id
- ReqRepType type
- ReqRepStatus status
- int errorCode
- string errorMessage
- int shard
- string clide

## ReqRepType =
{ UnknownReqRepType = 0, Login = 2, AllInOneLogin = 7, GetClidesByFacebook = 36, AttachFacebook = 200, AttachGameCenter = 201, AttachDeviceCintaToken = 204, AttachGooglePlay = 205, AttachSupercellId = 206, AttachSignInWithApple = 207, GetIdentity = 210, AddTempLoginCode = 211, RecoverLogin = 212, ValidateAuthToken = 213, LoadSupercellId = 214, GetLoginsByLookups = 215, GetLoginsByClides = 216 } 

## ReqRepStatus =
{ UnknownRepReqStatus = 0, OK = 200, FORBIDDEN = 403, NOT_FOUND = 404, TIMEOUT = 405, WRONG_LOGIN_VERSION = 406, RELOAD = 409, ERROR = 500, OUT_OF_SYNC = 501, LOOKUP_DETACHED = 502, ACCOUNT_SINGLE_RESTRICTED = 503, ACCOUNT_MIGRATION_COOLDOWN = 504, INVALID_TOKEN = 505 }

## VerificationResult = 
{ UNKNOWN = 1, OK = 2, INVALID = 3 }

## LookUpKeyType = 
{ UnknownLookupKey = 0, Facebook = 1, LegacyGameCenter = 2, Username = 3, DeviceToken = 4, DeviceCintaToken = 5, GooglePlay = 6, SCID = 7, SignInWithApple = 8, GameCenterTP = 9 }

## SignedMessage = 
{ byte[] message, byte[] signature }

## IdentityTO = 
{ string clide }

## FacebookClideTO = 
{ string facebookId, string clide }

## LoginLookupTO = 
{ string clide, string lookupKey }