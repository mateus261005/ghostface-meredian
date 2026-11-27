# Ghostface para Meredian

Feche o Meredian, cole a linha abaixo no PowerShell e informe a pasta que contém o `3DXChat.exe`. O comando verifica a compatibilidade e guarda um backup do item original.

```powershell
$u='https://github.com/mateus261005/ghostface-meredian/releases/download/v1.0.0/Ghostface-Meredian-Instalacao-Local.zip'; & { $ErrorActionPreference='Stop'; $p=(Read-Host 'Pasta onde fica o 3DXChat.exe').Trim().Trim('"'); if (!(Test-Path -LiteralPath (Join-Path $p '3DXChat.exe') -PathType Leaf)) { throw 'Pasta do Meredian invalida.' }; $a=(Get-Item -LiteralPath (Join-Path $p 'AssetBundles/wear/male/s_mask_1m_ni')).FullName; $h=(Get-FileHash -LiteralPath $a).Hash; if ($h -eq 'C21850EE9961CD0F5DFEBCF0BA2F6C9A7025092907127A74AEF7C0121B42EE71') { Write-Host 'Ja instalado. Pode abrir o jogo.'; return }; if ($h -ne '0A0F200F79169C7D28F3109B07BE6B5AF512601B7F6221C05733762121243F1B') { throw 'Versao do item incompativel.' }; $id=[guid]::NewGuid().ToString('N'); $d=Join-Path $env:TEMP "ghostface-$id"; New-Item -ItemType Directory -Path $d | Out-Null; $z=Join-Path $d 'mod.zip'; $n="$a.$id.tmp"; try { Invoke-WebRequest -UseBasicParsing $u -OutFile $z; if ((Get-FileHash -LiteralPath $z).Hash -ne '264F960E382BD16B32D460D6A664D23FF4560D0C4E8E5CBFD7C650271BE00D75') { throw 'ZIP invalido.' }; Expand-Archive -LiteralPath $z -DestinationPath $d; Copy-Item -LiteralPath (Join-Path $d 's_mask_1m_ni') -Destination $n; [IO.File]::Replace($n,$a,"$a.$id.original.bak"); Write-Host 'Instalado. Pode abrir o Meredian.' } finally { if (Test-Path -LiteralPath $n) { Remove-Item -LiteralPath $n } } }
```

O efeito é local. Na instalação modificada, qualquer avatar que use o item correspondente será exibido com o Ghostface.
