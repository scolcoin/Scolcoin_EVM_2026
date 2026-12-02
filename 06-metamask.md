# MetaMask y operación diaria

## Añadir Scolcoin Mainnet

```text
Network name: Scolcoin Mainnet
New RPC URL: https://mainnet-rpc.scolcoin.com
Chain ID: 65450
Currency symbol: SCOL
Block explorer URL: https://explorer.scolcoin.com
```

## Probar un envío

1. Usa una cuenta de prueba.
2. Comprueba saldo y nonce.
3. Envía una cantidad pequeña, por ejemplo `1 SCOL`.
4. Copia el hash y ábrelo en el explorador.
5. Espera el receipt y la confirmación.

## Transacción atascada

Consulta el nonce real:

```bash
curl -sS https://mainnet-rpc.scolcoin.com \
  -H 'Content-Type: application/json' \
  --data-raw '{"jsonrpc":"2.0","id":1,"method":"eth_getTransactionCount","params":["0xTU_DIRECCION","pending"]}'
```

Si MetaMask intenta usar un nonce mayor al devuelto, ve a **Configuración → Avanzado → Borrar actividad de la cuenta** y vuelve a intentar. No envíes transacciones falsas para rellenar nonces.

## Enlaces

- RPC: <https://mainnet-rpc.scolcoin.com>
- Explorador: <https://explorer.scolcoin.com>
- Estado: <https://status.scolcoin.com>
