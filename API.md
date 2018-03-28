Definitions of elements: 
Type will be written in brackets - (Type).
1. (Transaction) = (String)
2. (TransactionsList) = [(Transaction), ...]
3. (Block) = {"Transactions": (TransactionsList), "Hash-code": (String), "Nonce": (Int)}
4. (Chain) = [(Block), ...]


User API:

Transaction creation (/addtransaction):
The server gets post request, that contains parameter: Transaction = (Transaction).
The server returns http status:
1. 200, if operation was successful,
2. 400, if user sends wrong body of request (wrong parameter or wrong number of parameters),
3. 500, if server doesn't work correctly.

Get the chain (/getchain):
The server gets request, that contains optional parameter Hash-code = (String) with hash-code, which is contained by last block in user's chain.
The server returns:
1. http code 200 and:
    - whole chain if the server didn't receive the parameter,
    - a part of the chain that the user doesn't have if the server received the parameter.
2. http code 400, if user sends wrong body of request (wrong parameter or wrong number of parameters).The chain returns (Chain).
3. http code 404, if user sends hash-code that the chain does not contains.


Miner API: 

Get the list of transactions (/gettransactions): 
The server gets request without parameters.
The server returns: 
1. http code 200 and the list of transactions,
2. http code 400, if user sends wrong body of request (wrong number of parameters).The list of transactions returns (TransactionsList).

Mining (/mining):
The server gets request, that contains several parameters TransactionsList = (TransactionsList) with transactions, which server will add to created block; and parameter Block = (Block) with block, where miner wants to connect created block. 
The server returnes: 
1. http status 200 and created block, if operation was successful, 
2. http status 400, if miner sends wrong body of request (wrong parameter or wrong number of parameters),
3. http status 500, if server doesn't work correctly.

Block addition (/addblock):
The server gets request, that contains parameter Block = (Block) with created block.
The server returnes http status:
1. 200, if operation was successful,
2. 400, if user sends wrong body of request (wrong parameter or wrong number of parameters),
3. 500, if server doesn't work correctly.