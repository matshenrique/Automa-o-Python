# Automacao de cadastro de produtos

Este projeto usa Python para cadastrar varios produtos em um sistema pela tela do computador. Em vez de preencher o formulario item por item, o programa le os dados de uma planilha CSV e digita cada produto automaticamente.

## Como funciona

O script principal, `cod.py`, segue estes passos:

1. Abre o Google Chrome e acessa a pagina de cadastro.
2. Preenche os campos de login.
3. Carrega os produtos do arquivo `produtos.csv`.
4. Preenche o formulario com os dados de cada produto e envia o cadastro.

O arquivo `produtos.csv` contem os dados usados no cadastro, como codigo, marca, tipo, categoria, preco, custo e observacoes.

O arquivo `auxiliar.py` e um pequeno apoio para identificar a posicao do ponteiro do mouse na tela. Isso pode ajudar a ajustar os cliques usados pela automacao.

## O que e necessario

- Python instalado.
- Google Chrome instalado.
- Uma sessao grafica aberta, pois o PyAutoGUI controla teclado e mouse.
- Acesso a pagina utilizada no script.

Instale as bibliotecas necessarias com:

```bash
pip install pyautogui pandas
```

## Como executar

Abra um terminal na pasta do projeto e execute:

```bash
python cod.py
```

Deixe o computador livre enquanto o programa estiver rodando. A automacao depende dos campos aparecerem na ordem esperada e do layout da pagina; mudancas no navegador, na resolucao ou no proprio sistema podem exigir ajustes no script.

## Antes de usar

- Confira se `produtos.csv` esta na mesma pasta que `cod.py` e se os nomes das colunas estao corretos.
- O script possui dados de login definidos diretamente no codigo. Troque-os pelos dados apropriados e evite compartilhar ou publicar credenciais. Para uso mais seguro, prefira carregar esses dados de variaveis de ambiente.
- Teste primeiro com poucos produtos para confirmar que os campos estao sendo preenchidos corretamente.

> Este projeto controla a interface do computador; ele nao acessa o sistema por uma API. Por isso, nao use o mouse ou o teclado durante a execucao.