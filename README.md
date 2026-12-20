# MVP — Análise de Dados e Boas Práticas

## Análise das concessões de benefícios por incapacidade temporária no Brasil

**Instituição:** PUC-Rio  
**Autora:** Jenifer Estefani Volles  
**Período analisado:** Agosto a outubro de 2026  
**Data de entrega:** 20/12/2026  

## 1. Contextualização e objetivo

Este projeto foi desenvolvido como parte do MVP da disciplina de Análise de Dados e Boas Práticas da pós-graduação da PUC-Rio.

O estudo tem como objetivo analisar as concessões de benefícios por incapacidade temporária previdenciária (031) e acidentária (091) no Brasil, identificando os principais motivos registrados e a representatividade das concessões relacionadas aos transtornos mentais e comportamentais e ao burnout.

A escolha do tema foi motivada pela minha experiência profissional na área de Recursos Humanos, especialmente no acompanhamento dos afastamentos de trabalhadores, e pelo interesse em compreender a representatividade das questões relacionadas à saúde mental no cenário nacional.

## 2. Fonte dos dados

Os dados utilizados são provenientes do Portal de Dados Abertos do Instituto Nacional do Seguro Social (INSS), referentes às competências de agosto, setembro e outubro de 2026.

- Base original: 2.333.389 registros.
- Base selecionada para o estudo: 952.903 registros.
- Variáveis iniciais da base de estudo: 8.
- Variáveis após o pré-processamento: 15.
- Cobertura geográfica: Brasil.

**Fonte oficial:** https://dadosabertos.inss.gov.br/pt_BR/dataset/beneficios-concedidos-plano-de-dados-abertos-jun-2023-a-dez-2027

**Arquivos utilizados:** https://drive.google.com/drive/folders/1cETWj_YHvga9xXWm32p9A88b7E_lOQmz

## 3. Perguntas de investigação

- **H1:** Quais são os dez principais motivos de concessão de benefícios por incapacidade temporária?
- **H2:** Como evoluiu a participação percentual dos transtornos mentais e comportamentais ao longo dos três meses?
- **H3:** Como as concessões se distribuem entre os sexos e as diferentes faixas etárias?
- **H4:** Quais faixas etárias concentram o maior número de concessões relacionadas aos transtornos mentais e comportamentais?
- **H5:** Como evoluíram, em números absolutos e percentuais, as concessões relacionadas ao burnout?

## 4. Metodologia

O desenvolvimento do projeto contemplou as seguintes etapas:

- Definição do problema e das perguntas de investigação.
- Identificação da fonte e elaboração do dicionário de variáveis.
- Carregamento e consolidação dos arquivos mensais.
- Diagnóstico da estrutura e da qualidade dos dados.
- Análise exploratória e estatísticas descritivas.
- Construção de visualizações e análise das relações entre variáveis.
- Pré-processamento e comparação de alternativas de tratamento.
- Validação da integridade dos dados.
- Respostas às perguntas de investigação, conclusões e limitações.

O estudo possui caráter exploratório e descritivo, sem aplicação de modelos preditivos de aprendizado de máquina.

## 5. Tecnologias e bibliotecas utilizadas

- Python
- Google Colab
- GitHub
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Gdown
- Python-calamine

As versões das bibliotecas utilizadas estão documentadas no notebook.

## 6. Acesso e execução do projeto

O notebook contém os códigos, resultados, visualizações, interpretações, decisões de tratamento e conclusões do estudo.

https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jenifervolles/mvp-puc-rio-analise-de-dados-e-boas-praticas-jenifer-volles/blob/main/MVP_An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas_Jenifer_Estefani_Volles.ipynb

## 7. Limitações do estudo

O período analisado compreende apenas três meses, não sendo suficiente para identificar tendências de longo prazo ou padrões de sazonalidade.

A ausência de identificadores únicos dos benefícios e de seus titulares impossibilita a confirmação de duplicidades e a identificação de concessões recorrentes relacionadas a uma mesma pessoa.

Dessa forma, os resultados representam concessões de benefícios, e não necessariamente pessoas distintas.

## 8. Autora

**Jenifer Estefani Volles**
Projeto acadêmico desenvolvido para a pós-graduação da PUC-Rio.
