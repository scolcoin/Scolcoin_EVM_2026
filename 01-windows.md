# Scolcoin en Windows

## Compatibilidad

Para Geth, Prysm o un validador se recomienda Windows 10/11 de 64 bits con Docker Desktop y WSL2. Windows de 32 bits no es plataforma de producción para un validador PoS. Puede funcionar como equipo ligero: navegador, MetaMask o aplicación que consuma el RPC HTTPS.

Un equipo ligero no sincroniza la cadena ni hace staking. Usa `https://mainnet-rpc.scolcoin.com`.

## Binarios

Descarga desde <https://scolcoin.com/info/> y verifica el checksum publicado:

```text
geth-windows-amd64-1.17.10.zip   # Windows 64 bits
geth-windows-386-1.17.10.zip     # Geth 32 bits; no validator de producción
go1.27.4.windows-amd64.zip
go1.27.4.windows-386.zip
```

Prysm debe instalarse solo con un binario compatible con la arquitectura y versión aprobadas. No copies claves de VPS1–VPS4 a Windows.

```powershell
Get-FileHash .\geth-windows-amd64-1.17.10.zip -Algorithm SHA256
```

## Devnet local

Este procedimiento crea una red local y no modifica Mainnet:

```powershell
git clone <URL_DEL_REPOSITORIO_SCOLCOIN>
Set-Location .\scolcoin\pos
Set-ExecutionPolicy -Scope Process Bypass
.\init.ps1
docker compose up -d
docker compose ps
.\verify.ps1
```

Logs:

```powershell
docker compose logs -f geth beacon-chain validator
```

Detener sin borrar datos:

```powershell
docker compose stop
```

## Mainnet desde Windows

```text
RPC: https://mainnet-rpc.scolcoin.com
Chain ID: 65450
Símbolo: SCOL
Explorador: https://explorer.scolcoin.com
```

No abras puertos entrantes del equipo. La conexión sale por HTTPS.

## Verificación RPC

```powershell
$body = '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
Invoke-RestMethod -Uri https://mainnet-rpc.scolcoin.com `
  -Method Post -ContentType 'application/json' -Body $body
```

El resultado esperado contiene `0xffaa`.

## Nodo completo

Para un nodo `full` o un validador de producción utiliza un servidor Linux de 64 bits. Docker Desktop sirve para pruebas; no es el destino recomendado para claves de producción.
