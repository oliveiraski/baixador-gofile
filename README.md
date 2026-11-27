# Baixador Gofile

Baixa pastas inteiras do [Gofile](https://gofile.io), com todas as subpastas, mantendo a mesma
organização do link. Chega de baixar arquivo por arquivo e arrumar as pastas na mão.

## Download

**[Baixar BaixadorGofile.exe](https://github.com/oliveiraski/baixador-gofile/releases/latest/download/BaixadorGofile.exe)**
(Windows 10 e 11, 64 bits)

Não precisa instalar nada. É só abrir.

## Como usar

1. Abre o `BaixadorGofile.exe`. Vai aparecer uma janela preta e a página abre no navegador.
2. Cola o link (`https://gofile.io/d/...`). Dá pra colar vários, um por linha.
3. Se a pasta tiver senha, põe no campo de senha.
4. Clica em **Baixar**.

Os arquivos vão para `Downloads\Gofile`, numa pasta com o mesmo nome da pasta do Gofile.
Para parar o programa, fecha a janela preta.

### Primeira vez abrindo

O Windows pode mostrar **"O Windows protegeu o computador"**, porque o programa não tem
assinatura digital. Clica em **Mais informações** e depois em **Executar assim mesmo**.

## O que ele faz

- **Mantém as pastas**: subpastas do link viram subpastas no seu PC, do mesmo jeito.
- **Confere tudo no final**: cada arquivo é verificado pelo md5 que o próprio Gofile informa.
  Se algum vier estragado, ele baixa de novo sozinho.
- **Continua de onde parou**: se fechar o programa, cair a internet ou o PC desligar, é só abrir
  de novo que o download continua, sem começar do zero.
- **Mais rápido**: o Gofile limita a velocidade de cada conexão, então arquivos grandes são
  baixados em vários pedaços ao mesmo tempo (no teste, a velocidade dobrou).
- **Não baixa de novo** o que você já tem com o mesmo tamanho.
- Nomes com caracteres que o Windows não aceita (`: ? * " < > |`) viram `_`.
  Caminhos muito longos também funcionam.

## Configurações

Clica em **Configurações** na página:

| Opção | O que faz |
|---|---|
| Arquivos ao mesmo tempo | Quantos arquivos baixam juntos (1 a 32). Muda na hora, sem parar nada. |
| Dividir arquivos grandes | Liga ou desliga o download em pedaços. Desliga se der erro ou se a sua internet for fraca. |
| Conexões por arquivo | Em quantos pedaços cada arquivo grande é baixado (2 a 16). |
| Pasta de destino | Onde salvar. Vale para os próximos links. |

## Problemas

- **"pasta com senha"**: põe a senha certa no campo e clica em **Tentar de novo**.
- **"subpasta privada"**: o dono deixou aquela subpasta fechada; não tem como baixar.
- **"notPremium"** ou parou de funcionar do nada: o Gofile mudou alguma coisa do lado deles.
  Confere se tem versão nova na página de [Releases](https://github.com/oliveiraski/baixador-gofile/releases).
- **Antivírus reclamou**: é comum com programas feitos em Python empacotados em `.exe`.

A configuração e a lista de downloads ficam em `%LOCALAPPDATA%\BaixadorGofile`.
