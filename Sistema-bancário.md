# 📂 Todas as exports do sistema bancário

```lua
exports['[HS]System_Bank']:createPix(player, chave) -- elemento player, chave pix
exports['[HS]System_Bank']:deletePix(player) -- elemento player
exports['[HS]System_Bank']:verifyChaves(chave) -- chave pix
exports['[HS]System_Bank']:verifyChaveCreate(player) -- elemento player
exports['[HS]System_Bank']:setDivida(player, 'Multa', 100) -- elemento player, tipo, valor
exports['[HS]System_Bank']:create_account(player) -- elemento player
exports['[HS]System_Bank']:getAccountBanking(player) -- elemento player
exports['[HS]System_Bank']:getMyPix(player) -- elemento player
exports['[HS]System_Bank']:sendPix(player, 100, chave) -- elemento player, valor, chave
exports['[HS]System_Bank']:sendPixMarket(100, chave) -- valor, chave
exports['[HS]System_Bank']:create_account(player) -- elemento player
exports['[HS]System_Bank']:getDividas(player, divida) -- elemento player, divida que deseja pesquisar
exports['[HS]System_Bank']:getDividasAccount(account, divida) -- account do player, divida que deseja pesquisar
```
