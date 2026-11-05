# ToxiCleaner + Garga Intel

App de uso interno da equipe de moderação da Gamers Club, para Windows. Reúne numa janela só as ferramentas de triagem de reports e as de consulta e punição de contas.

Este repositório é só o canal de atualização: guarda os instaladores e a versão atual. O código fica em um repositório privado.

**Versão atual: 1.7**

## Instalar

1. **[Baixe o instalador](https://github.com/celsowilliam/Toxi-Cleaner/releases/download/1.7/ToxiCleaner_Setup_1.7.exe)**.
2. Abra o arquivo baixado e clique em **Instalar**.
3. Pronto: o ToxiCleaner aparece na Área de Trabalho e no Menu Iniciar.

Não precisa de senha de administrador nem de escolher pasta.

Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o app não tem assinatura digital. Baixe sempre por este link e nunca desative o antivírus.

## Requisitos

- Windows 10 ou 11, 64 bits
- Microsoft Edge instalado
- Internet
- Acesso de staff à Gamers Club
- Código da equipe (peça ao responsável, por canal privado)

## Primeira abertura

1. Digite o **código da equipe**. Sem ele o app fica bloqueado.
2. Informe seu GCID e seu nome, se o app pedir.
3. Quando o navegador do robô abrir, faça o login na Gamers Club. A sessão fica salva neste computador.

Nunca publique o código da equipe nem envie em canal aberto. Se ele for trocado, o app pede o novo.

## Atualizar

**Quem está nas versões 1.3 a 1.5:** ao abrir, o app oferece a versão nova. Aceite e aguarde. Se der erro, use o instalador acima.

**Quem está na 1.7 em diante:** ao abrir, o app mostra "Nova versão disponível" com o botão **Baixar**. Feche o app e abra o instalador baixado. Ele atualiza por cima e mantém seu login e seus dados.

## O que há na 1.7

- ToxiCleaner e Garga Intel unificados numa janela só
- Conexão com a equipe pelo código único
- Limpeza confere o número do report antes de ler e antes de gravar
- Report duplicado grava **Inválido** com o link do report válido
- Link do Drive sem acesso grava o link de um print como prova; sem o print, o report vai para Revisão Manual
- Scanner com comparação de contas lado a lado e colunas que podem ser reorganizadas
- Punição aceita a URL da GC e a URL do painel
- Win+V funciona nos campos do app
- Aviso de versão nova ao abrir o app

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| O antivírus bloqueou | Fale com o responsável antes de liberar qualquer coisa. |
| "O servidor não aceitou o código da equipe" | O código foi trocado. Peça o novo ao responsável. |
| O robô pede login no meio da limpeza | Faça o login na janela do navegador. O robô continua sozinho. |
| "Sem acesso" foi para Revisão Manual | O print não foi enviado. Revise esse report manualmente. |
| Report com "Erro de leitura" | Nada foi gravado nele. Rode a limpeza do dia de novo ou revise manualmente. |

## Desinstalar

Vá em **Configurações do Windows > Aplicativos > Aplicativos instalados**, procure **ToxiCleaner + Garga Intel** e clique em **Desinstalar**.

Seu login e seu histórico continuam no computador. Se você saiu da equipe ou vai entregar o PC, apague também a pasta `%LOCALAPPDATA%\Programs\ToxiCleaner`.

## Outros arquivos

| Arquivo | Para quê |
|---|---|
| [ToxiCleaner_1.7_pasta.zip](https://github.com/celsowilliam/Toxi-Cleaner/releases/download/1.7/ToxiCleaner_1.7_pasta.zip) | Versão portátil, sem instalar. |
| [gc_toxicidade_bot.exe](https://github.com/celsowilliam/Toxi-Cleaner/releases/download/1.7/gc_toxicidade_bot.exe) | Usado pela atualização dos apps antigos. |

## Conferir o download

SHA-256 dos arquivos da versão 1.7:

```
ToxiCleaner_Setup_1.7.exe  172F364E0C54FCF19B824D6148D44AFA37F13AE883889DDE0F31CEF4559CC9A2
ToxiCleaner_1.7_pasta.zip  F4032D3271D6ACAC0DA6CE005BE38E38D73A4F09F0E308B12FFABE8AD01B2E9A
gc_toxicidade_bot.exe      908AEF6885588F3C73FC63518B91CBD2BC23D6478A1D442D6F2D9DACEC1845A3
```

No PowerShell: `Get-FileHash .\ToxiCleaner_Setup_1.7.exe -Algorithm SHA256`

## Suporte

Fale com o responsável pelo app no canal interno da equipe.
