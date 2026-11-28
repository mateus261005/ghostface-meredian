# Ghostface para Meredian

A versão 1.2.0 mantém a miniatura original do item na aba Masks.

Feche o Meredian, cole a linha abaixo no PowerShell e informe a pasta do jogo. O comando aceita uma instalação original compatível ou uma das versões 1.0.0 e 1.1.0 e cria um backup.

```powershell
$p=(Read-Host 'Pasta do Meredian').Trim().Trim('"')
& { $ErrorActionPreference='Stop'; if (!$p) { throw 'Informe a pasta do jogo.' }; $a=(Get-Item -LiteralPath (Join-Path $p 'AssetBundles/wear/male/s_mask_1m_ni')).FullName; $h=(Get-FileHash -LiteralPath $a).Hash; $original='0A0F200F79169C7D28F3109B07BE6B5AF512601B7F6221C05733762121243F1B'; $previous='C21850EE9961CD0F5DFEBCF0BA2F6C9A7025092907127A74AEF7C0121B42EE71'; $v11='BD46026C3A3846475E865DDED521B3350480012E02ED847183F0438CF859F419'; $mod='F2E35011A299AAACA9D9183A63FF51E8F91DA2A6F336B88AF947059DBFF37FB5'; if ($h -eq $mod) { Write-Host 'Ja atualizado.'; return }; if ($h -notin @($original,$previous,$v11)) { throw 'Versao do item incompativel.' }; $id=[guid]::NewGuid().ToString('N'); $d=Join-Path $env:TEMP "ghostface-$id"; New-Item -ItemType Directory -Path $d | Out-Null; $zip=Join-Path $d 'mod.zip'; $tmp="$a.$id.tmp"; $bak="$a.$id.previous.bak"; if ($h -eq $original) { $bak="$a.ghostface-original.bak"; if (Test-Path -LiteralPath $bak) { $bak="$a.$id.original.bak" } }; try { Invoke-WebRequest -UseBasicParsing 'https://github.com/mateus261005/ghostface-meredian/releases/download/v1.2.0/Ghostface-Meredian-Miniatura-Original.zip' -OutFile $zip; if ((Get-FileHash -LiteralPath $zip).Hash -ne 'bd1582922cff43ac1024eb7c3a0d045268de9fb0b2ad62ca78b7f5eb61c34d49') { throw 'Download incompativel.' }; Expand-Archive -LiteralPath $zip -DestinationPath $d; Copy-Item -LiteralPath (Join-Path $d 'AssetBundles/wear/male/s_mask_1m_ni') -Destination $tmp; [IO.File]::Replace($tmp,$a,$bak); Write-Host 'Ghostface v1.2.0 instalado. Pode abrir o Meredian.' } finally { if (Test-Path -LiteralPath $tmp) { Remove-Item -LiteralPath $tmp } } }
```

A alteração é local. Qualquer avatar que equipar o item correspondente aparecerá com Ghostface nessa instalação.
