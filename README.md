# Gestão Financeira — Instaladores

Instaladores do sistema **Gestão Financeira** (MigSoftware · Solução Sob Medida).

Este repositório guarda **somente os arquivos de instalação**. O código-fonte do sistema é privado.

- `versao.txt` — linha 1: número da versão mais recente; linha 2: impressão digital (SHA-256) do instalador. O sistema consulta este arquivo para avisar de atualização e confere o arquivo baixado.
- `Instalar Gestao Financeira X.Y.Z.exe` — o instalador da versão mais recente.

## Atualização automática
O sistema instalado procura versão nova aqui. Quando houver, aparece "Nova versão disponível" no rodapé; um clique em **Atualizar agora** baixa, confere, fecha o sistema, instala por cima e abre de novo. Os dados ficam preservados (é feita uma cópia do banco antes).

## Instalar na mão
1. Feche o sistema.
2. Baixe o instalador mais recente e execute-o **na mesma pasta** em que o sistema já está instalado.

> O Windows pode mostrar o aviso azul do SmartScreen. Clique em **Mais informações → Executar assim mesmo**.
