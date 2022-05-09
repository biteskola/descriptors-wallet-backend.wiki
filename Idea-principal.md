# Bitcoin descriptors wallet

## Backend

- Realizado hasta ahora: https://github.com/biteskola/descriptors-wallet-backend que es lb-bas@0.0.4 + bitcoin component
- Idea general para el backend:
  - Tres endpoints:
    * POST addresses/{descriptor}:
      - deriveaddress => bitcoin-cli
      - RESPONSE: [ { pubkey: '', address: '' }, { pubkey: '', address: '' } ... }
    * POST addressInfo/{address}:
      - ElectrumClient.blockchainScripthash_getbalance(address)
      - ElectrumClient.blockchainScripthash_gethistory(address)
      - ElectrumClient.blockchainScripthash_listunspent(address)
      - RESPONSE: [ { type: 'receive'/'change', pubkey: '', address: '', balance: { confirmed: '', unconfirmed: '' }, transactions: [{ pubkey: '', address: '' } ... ], utxos: {...}}
     * POST walletInfo/{descriptor}:
       - let allAdresses = { pubkey: {}, address: {receive: [], change: []}, balance: { confirmed: 0, unconfirmed: 0 }, transactions: [{}], utxos: [{}]}
       - const addreses = POST addresses/{descriptor}
       - addreses.map( address => {
         - const addressData = POST addressInfo/{address}
         - allAdresses['pubkey'].push(address.pubkey)
         - allAdresses['address'][address.type].push(address.address)
         - allAdresses['balance']['confirmed'] += address.balance.confirmed
         - allAdresses['balance']['unconfirmed'] += address.balance.unconfirmed
         - address.transactions.map(tx => {
            - allAdresses['transactions'].push(tx)
         - })
         - address.utxos.map(utxo => {
            - allAdresses['utxos'].push(utxos)
         - })
       })
       - return allAdresses

- Siguientes pasos:
  - [x] Crear la estructura de los 3 endpoints definidos necesarios. Mainly all structure for 3 endpoints created. Metadata for swagger and ts done on POST addresses/{descriptor} and POST addressInfo/{address}and POST. walletInfo/{descriptor} needs improvements on swagger configurations. POST addresses/{descriptor} is ok. [here](https://github.com/biteskola/descriptors-wallet-backend/tree/add-bitcoin-component)
  - [ ] Crear primer endpoint (POST addresses/{address}) con sus tests.
  - [ ] Meter electrs container, que nodejs que comunique como el haciendo un endpoint generico con el de el componente bitcoin y testearlo.
  - [ ] [mejora] [dejarlo hasta antes de implementar el endpoint] walletInfo/{descriptor} needs improvements on swagger.

## Frontend

- De momento vuejs.
- Idea vieja para la maqueta: https://github.com/biteskola/btc-explorer/issues/8 https://github.com/biteskola/btc-explorer-html-layout. Mixear esa idea con el dibujo realizado.
- Hacerlo simple. Dos pantallas:
  - Inicial: Pide el descriptor en texto o leyendo QR. (gap = 20)
  - Principal: Menu a la izquierda contraible con opcion: general, transacciones, direcciones, PSBT sin firmar, utxos, configuracion. Abajo a la derecha bloque en el que esta y tipo de network.