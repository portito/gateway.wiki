# Autentizace


## Přístupový token
Základním prvkem veškeré komunikace přes REST API je přístupový token, který je vytvořen na základě předávaných přístupových údajů ve formě <ClientID>:<ClientSecret>. 

Token je předáván jako autorizační parametr v hlavičce HTTP dotazu prostřednictvím Authorization: Bearer <Access-Token>. Token je nutné předávat pro každé další volání na API.

#### Lifecycle tokenu
#### Best practice
Použijte nižší čas expirace access tokenu.

Čas expirace pro obnovovací tokeny je o něco delší dobu než access tokeny. Access token má platnost 30min, obnovovací token má platnost 60min.

####  Popis 
#### REQUEST
#### POST /api/oauth2/token

#### Request header
--

#### Body
--

#### RESPONSE
--

#### Odkazy na další dokumentaci
[IETF](https://tools.ietf.org/html/draft-ietf-oauth-v2-31)
[OAuth](https://oauth.net/2/)

