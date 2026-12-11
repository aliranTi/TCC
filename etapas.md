# Etapas do TCC

Última atualização: 03/12/2026.

Este arquivo serve como roteiro de execução do TCC. A ideia é consultar esta página antes de começar uma nova sessão de escrita para saber **o que fazer agora**, **o que ainda falta** e **quando uma etapa pode ser considerada concluída**.

---

## 1. Objetivo do trabalho

Desenvolver uma ferramenta web capaz de interpretar modelos do FTOOL e auxiliar na análise estrutural e no pré-dimensionamento de estruturas treliçadas de palitos destinadas à CP3.

### Questão de pesquisa

> Como integrar a interpretação de modelos do FTOOL à análise e ao pré-dimensionamento de pontes de palitos em uma ferramenta web acessível aos participantes da CP3?

### Regra principal de escrita

O TCC não deve ser apresentado apenas como documentação de software.

A narrativa do trabalho deve seguir esta sequência:

**problema de engenharia → fundamentos → solução computacional → método de verificação → resultados → limitações → conclusão**

O código é o meio utilizado para resolver o problema, não o objeto principal do texto.

---

## 2. Situação atual

- [x] Estrutura básica do TCC criada em LaTeX.
- [x] Introdução escrita e revisada.
- [x] Problema de pesquisa definido.
- [x] Objetivo geral definido.
- [x] Cinco objetivos específicos definidos.
- [x] Organização do trabalho adicionada à introdução.
- [x] Bibliografia inicial criada e revisada.
- [x] Fundamentação teórica redigida.
- [x] Trabalhos relacionados escritos; etapa de redação encerrada pelo autor em 21/10/2026.
- [x] Metodologia escrita e estruturada com diagramas e procedimentos de verificação.
- [x] Plano de verificação executado e documentado.
- [x] Resultados escritos.
- [x] Conclusão escrita.
- [x] Resumo e abstract finais redigidos.
- [x] Revisão final de texto, referências e formatação (pré-banca).
- [x] Levantamento completo das 121 anotações da banca (`TCC-Atualizado-revAlyssonMilanez.pdf`) em `levantamento-anotacoes-banca.md`.
- [x] Plano detalhado de correções (1:1) elaborado em `plano-correcoes-tcc.md`.
- [ ] Correções pós-banca aplicadas e verificadas nos arquivos LaTeX (`ANN-001` a `ANN-121`).
- [ ] Recompilação final e conferência visual do PDF para entrega oficial.

### Prioridade atual

**Etapa de correções pós-banca (`ANN-001` a `ANN-121`).**

As 121 anotações do revisor da banca em `TCC-Atualizado-revAlyssonMilanez.pdf` (distribuídas em 53 das 80 páginas) foram extraídas em `levantamento-anotacoes-banca.md` e organizadas em um plano ponto a ponto em `plano-correcoes-tcc.md` (71 itens de prioridade alta, 47 de prioridade média e 3 de prioridade baixa). A etapa atual consiste em revisar cada encaminhamento com base nesse plano, aplicar as alterações por arquivo-fonte e recompilar o PDF final para entrega oficial.

### Acompanhamento

- Atualizar este roteiro junto de cada nova alteração, preservando a organização por capítulos e checklists. Marcar uma tarefa como concluída somente após a verificação correspondente.
- Manter o roteiro voltado ao conteúdo e ao andamento do TCC, sem informações de versionamento. Corrigir diretamente erros pontuais de escrita, sem transformá-los em tarefas ou registros neste arquivo.

---

# 3. Ordem recomendada de trabalho

Não escrever o TCC necessariamente na ordem em que ele aparece no PDF.

A sequência recomendada é:

1. consolidar a Introdução;
2. concluir a Fundamentação Teórica;
3. escrever os Trabalhos Relacionados;
4. documentar a Metodologia com base no código atual;
5. definir e executar os testes de validação;
6. escrever Resultados e Discussão;
7. revisar a Introdução à luz dos resultados;
8. escrever a Conclusão;
9. escrever Resumo e Abstract;
10. revisar o documento completo.

---

# 4. Capítulo 1 — Introdução

Arquivo:

`2-textuais/1-introducao.tex`

## Finalidade

Explicar:

- o contexto das competições de pontes de palitos;
- o papel da análise estrutural;
- a utilização do FTOOL;
- a necessidade de transformar os resultados estruturais em informações úteis ao pré-dimensionamento;
- o problema de pesquisa;
- os objetivos do trabalho;
- a organização do documento.

## Estado

**Concluído.**

Evitar acrescentar detalhes de implementação, equações, funcionamento do parser ou arquitetura do sistema neste capítulo.

## Antes de considerar concluído

- [x] Contexto apresentado.
- [x] CP3 apresentada.
- [x] FTOOL contextualizado.
- [x] Problema de pesquisa explícito.
- [x] Objetivo geral coerente com o problema.
- [x] Objetivos específicos verificáveis.
- [x] Limitação das estimativas mencionada.
- [x] Organização do trabalho apresentada.
- [x] Fazer uma leitura final após concluir Resultados e Conclusão.

---

# 5. Capítulo 2 — Fundamentação teórica

Arquivo:

`2-textuais/2-fundamentacao-teorica.tex`

## Finalidade

Fornecer ao leitor os conceitos necessários para compreender o problema e a solução.

Este capítulo **não deve explicar como o código foi implementado**.

## Estrutura recomendada

### 2.1 Pontes treliçadas de palitos de picolé

Abordar:

- uso de competições de pontes no ensino;
- relação entre teoria, projeto, construção e ensaio;
- características das pontes de palitos;
- contexto da CP3 quando necessário.

Referências já disponíveis:

- `silva2024metodologia`
- `lamberti2025ponte`
- `rodriguessilva2022trelicadas`

### 2.2 Análise estrutural de treliças

Explicar:

- nós e barras;
- condições de apoio;
- carregamentos;
- esforços internos;
- reações;
- deslocamentos;
- esforço axial;
- diferença entre tração e compressão.

Não aprofundar ainda o algoritmo do programa.

### 2.3 Ferramentas computacionais aplicadas à análise estrutural

Discutir o papel de programas e métodos computacionais na análise e no ensino.

Referências:

- `branchier2020softwares`
- `maciel2022ftool`
- `martha2022ftool`
- `passinho2025ftool`

#### 2.3.1 FTOOL

Apresentar:

- objetivo do programa;
- modelagem de estruturas planas;
- carregamentos e apoios;
- resultados fornecidos;
- uso educacional.

Não explicar ainda como o arquivo `.ftl` é interpretado pelo projeto.

#### 2.3.2 anaStruct

Apresentar:

- biblioteca Python de análise estrutural 2D;
- representação programática de estruturas;
- possibilidade de integração com aplicações computacionais.

Referências:

- `dumka2025anastruct`
- `vink2026anastruct`

### 2.4 Pré-dimensionamento de barras de palitos

Introduzir a ligação entre:

**esforço obtido → propriedades do material → geometria da seção → estimativa da composição da barra**

#### 2.4.1 Tração

Abordar conceitualmente:

- força axial de tração;
- tensão normal;
- área resistente;
- resistência do material.

#### 2.4.2 Compressão e flambagem

Abordar:

- esforço de compressão;
- estabilidade;
- esbeltez;
- flambagem;
- influência da geometria e do comprimento.

Referências importantes:

- `souza2015flambagem`
- `silva2026ruptura`
- `abnt2022nbr7190`

### 2.5 Limitações do modelo teórico

Explicar que:

- madeira possui variabilidade;
- colagem e montagem influenciam o protótipo;
- imperfeições geométricas não são totalmente representadas;
- consistência do cálculo não equivale a validação física da ponte;
- o resultado do sistema deve ser tratado como pré-dimensionamento.

## O que ainda falta no Capítulo 2

A versão atual já contém as seções de pontes treliçadas, análise estrutural, ferramentas computacionais (FTOOL e anaStruct), pré-dimensionamento, tração, compressão e considerações sobre o modelo. As equações de tensão normal e de área da seção composta também foram incluídas. A existência dessas seções não encerra sua revisão.

- [x] Adicionar uma referência clássica de Análise Estrutural ou Resistência dos Materiais: Hibbeler, cadastrado como `hibbeler2018resistencia`.
- [x] Consolidar a seção de treliças.
- [x] Consolidar análise estrutural.
- [x] Consolidar FTOOL.
- [x] Consolidar anaStruct.
- [x] Consolidar tração.
- [x] Consolidar compressão/flambagem.
- [ ] Revisar as afirmações normativas com a NBR 7190-1.
- [ ] Conferir se toda afirmação técnica importante possui fonte adequada.

## Critério de conclusão

O capítulo está pronto quando um leitor consegue entender **todos os conceitos usados no restante do TCC sem precisar conhecer o código**.

---

# 6. Capítulo 3 — Trabalhos relacionados

Arquivo:

`2-textuais/3-trabalhos-relacionados.tex`

## Finalidade

Mostrar o que outros trabalhos já fizeram e deixar clara a contribuição desta proposta.

Não transformar esta seção em uma segunda fundamentação teórica.

## Trabalhos candidatos

Avaliar principalmente:

- `silva2024metodologia`
- `lamberti2025ponte`
- `silva2026ruptura`
- `dumka2025anastruct`
- `fairclough2021layopt`
- trabalhos sobre FTOOL e análise computacional que tenham relação direta com a proposta.

## Para cada trabalho, responder

1. Qual era o objetivo?
2. Qual problema foi tratado?
3. Qual método ou ferramenta foi utilizado?
4. Houve implementação computacional?
5. Houve validação?
6. Quais resultados foram apresentados?
7. Qual a diferença em relação a este TCC?

## Tabela comparativa sugerida

| Trabalho | FTOOL | Análise estrutural | Pré-dimensionamento | Aplicação web | Validação |
| --- | --- | --- | --- | --- | --- |

A tabela deve ser acompanhada de análise textual. Não deixar a comparação apenas na tabela.

## Critério de conclusão

- [x] Pelo menos 4 trabalhos realmente comparados: o capítulo apresenta sete trabalhos.
- [x] Diferenças entre eles e esta proposta explicitadas.
- [ ] Nenhum resultado atribuído a uma fonte sem confirmação.
- [x] Contribuição do TCC apresentada na síntese comparativa.

---

# 7. Capítulo 4 — Metodologia

Arquivo:

`2-textuais/4-metodologia.tex`

## Estado

**Redação concluída.** O capítulo contempla visão geral da metodologia, pré-processamento no FTOOL, interpretação dos arquivos FTL (com diagramas em TikZ), análise estrutural, pré-dimensionamento, aplicação web, procedimentos de verificação e comparação com a planilha preexistente.

## Regra principal

Antes de escrever cada subseção, conferir o estado atual do repositório:

`aliranTi/ftool-parser-python`

O texto deve descrever **o que realmente está implementado**, não uma arquitetura antiga ou planejada.

## Estrutura recomendada

### 4.1 Caracterização do trabalho

Explicar a natureza aplicada/computacional do trabalho e como a ferramenta será avaliada.

### 4.2 Visão geral da solução

Apresentar um diagrama com o fluxo:

`arquivo .ftl → parser → modelo estrutural → anaStruct → análise → pré-dimensionamento → resultados`

### 4.3 Interpretação dos arquivos FTL

Explicar:

- leitura do arquivo;
- versões suportadas;
- reconstrução da topologia;
- nós derivados dos endpoints;
- materiais;
- seções;
- apoios;
- cargas;
- normalização das unidades.

Não documentar cada função do código.

### 4.4 Conversão para o modelo de análise

Explicar como o modelo interpretado é convertido para o anaStruct:

- correspondência de nós e barras;
- propriedades;
- apoios;
- cargas;
- elementos de treliça/pórtico quando aplicável.

### 4.5 Análise estrutural

Descrever:

- resultados utilizados;
- reações;
- esforços axiais;
- deslocamentos;
- convenção de sinais;
- unidades.

### 4.6 Pré-dimensionamento

Explicar claramente:

- hipóteses;
- propriedades adotadas;
- tração;
- compressão;
- flambagem;
- critérios de aprovação;
- fatores utilizados.

### 4.7 Quantidade física de palitos

Distinguir:

- número de camadas da seção;
- palitos necessários ao longo da barra;
- comprimento comercial;
- emendas/sobreposição;
- quantidade física total.

**Nunca usar “camadas” e “palitos físicos” como sinônimos.**

### 4.8 Aplicação web

Apresentar:

- Next.js/React/TypeScript;
- execução do Python no navegador;
- Pyodide;
- Web Worker;
- seleção do arquivo;
- prévia;
- confirmação;
- cálculo;
- relatório.

### 4.9 Estratégia de verificação

Definir previamente como cada parte será testada.

## Critério de conclusão

O capítulo deve permitir que outra pessoa compreenda e reproduza **o método**, mesmo sem ler diretamente todo o código.

---

# 8. Plano de verificação e validação

Esta é uma das partes mais importantes do TCC.

Executar preferencialmente nesta ordem.

## 8.1 Parser e topologia

Objetivo:

Verificar se o sistema interpreta corretamente um modelo conhecido.

Comparar:

- número de nós;
- número de barras;
- coordenadas;
- conectividade;
- apoios;
- cargas;
- materiais;
- seções.

- [x] Caso simples definido.
- [x] Resultado esperado registrado.
- [x] Resultado do parser registrado.
- [x] Diferenças analisadas.

## 8.2 Análise estrutural

Comparar os resultados do sistema com o FTOOL.

Priorizar:

- reações de apoio;
- esforços axiais;
- eventualmente deslocamentos.

Tabela sugerida:

| Elemento | FTOOL | Ferramenta | Diferença absoluta | Diferença percentual |
| --- | ---: | ---: | ---: | ---: |

- [x] Pelo menos um modelo simples.
- [x] Pelo menos um modelo representativo da CP3.
- [x] Convenção de sinais documentada.
- [x] Unidades documentadas.
- [x] Diferenças discutidas.

## 8.3 Pré-dimensionamento

Não usar apenas o resultado do próprio programa para verificar o programa.

Selecionar algumas barras e reproduzir o cálculo de forma independente.

Verificar:

- [x] barra em tração;
- [x] barra em compressão;
- [x] área;
- [x] tensão;
- [x] esbeltez;
- [x] flambagem;
- [x] número de camadas;
- [x] quantidade física de palitos.

## 8.4 Python versus navegador

Executar o mesmo caso:

- diretamente em Python;
- por Pyodide na aplicação web.

Comparar os resultados numéricos.

- [x] Caso definido.
- [x] Resultados equivalentes.
- [x] Eventuais diferenças justificadas.

## 8.5 Relatório e interface

Conferir se os dados exibidos correspondem aos dados calculados.

- [x] diagramas;
- [x] tabela por membro;
- [x] reações;
- [x] quantidade total;
- [x] unidades;
- [x] nomes/IDs das barras.

## 8.6 Validação experimental

Somente incluir como resultado do TCC caso realmente seja executada.

Se não houver ensaio experimental, deixar claro que:

> a verificação computacional do software não constitui validação experimental da capacidade resistente do protótipo físico.

---

# 9. Capítulo 5 — Resultados e discussão

Arquivo:

`2-textuais/5-resultados.tex`

## Regra principal

Metodologia explica **como foi feito**.

Resultados mostram **o que aconteceu**.

Não misturar os dois.

## Estrutura sugerida

### 5.1 Verificação da interpretação dos arquivos FTL

Apresentar os casos e as comparações do parser.

### 5.2 Comparação da análise estrutural

Apresentar FTOOL versus sistema.

Usar tabelas e, quando útil, figuras.

### 5.3 Resultados do pré-dimensionamento

Mostrar:

- barras tracionadas;
- barras comprimidas;
- modo governante;
- camadas;
- quantidade física de palitos.

### 5.4 Aplicação web

Mostrar o fluxo final do sistema com capturas das principais telas.

### 5.5 Estudo de caso

Executar uma ponte representativa do contexto da CP3.

### 5.6 Limitações

Discutir:

- propriedades adotadas para a madeira;
- hipóteses de cálculo;
- formato FTL parcialmente interpretado;
- dependências computacionais;
- diferenças entre modelo e protótipo físico.

## Critério de conclusão

Cada objetivo específico da introdução deve possuir uma evidência correspondente nos resultados ou na metodologia.

---

# 10. Capítulo 6 — Conclusão

Arquivo:

`2-textuais/6-conclusao.tex`

Escrever somente depois dos resultados.

## Estrutura

1. retomar o problema;
2. retomar o objetivo geral;
3. sintetizar a solução desenvolvida;
4. apresentar as principais evidências obtidas;
5. responder à questão de pesquisa;
6. apontar limitações;
7. propor trabalhos futuros.

## Não fazer

- introduzir referências novas;
- apresentar resultados que não apareceram no Capítulo 5;
- afirmar validação experimental sem experimento;
- repetir literalmente a introdução.

---

# 11. Referências

Arquivo:

`3-pos-textuais/referencias.bib`

## Regras

- Preferir artigo, livro, norma, documentação oficial e publicação institucional.
- Conferir autores, título, ano, volume, páginas e DOI na fonte original.
- Não usar uma referência apenas porque ela tem palavras parecidas com o tema.
- Toda citação deve sustentar a afirmação feita no texto.
- Não colocar referências na bibliografia apenas para aumentar a quantidade.

## Pendências atuais

- [x] Corrigir o sobrenome de Pedro Cesar Miranda e Silva em `lamberti2025ponte`.
- [x] Completar páginas/ISSN de `martha2022ftool`.
- [x] Confirmar o DOI de `silva2026ruptura` diretamente na fonte oficial: `10.37702/REE2236-0158.v45p389-402.2026`, conferido no artigo integral em 06/10/2026 e incluído no `.bib`.
- [x] Adicionar um livro clássico de Análise Estrutural ou Resistência dos Materiais: `hibbeler2018resistencia`.
- [x] Fazer nova conferência de todas as chaves ao final do Capítulo 2.
- [x] Fazer conferência final entre todas as `\cite{}` e o arquivo `.bib`.

---

# 12. Figuras e tabelas que provavelmente serão necessárias

Planejar desde cedo:

- [x] diagrama geral da arquitetura/fluxo da ferramenta;
- [x] exemplo de estrutura no FTOOL;
- [x] representação do modelo interpretado;
- [x] diagrama axial;
- [ ] deformada;
- [x] visualização do pré-dimensionamento;
- [x] captura da interface web;
- [x] tabela FTOOL versus ferramenta;
- [x] tabela de verificação manual do pré-dimensionamento;
- [x] tabela de trabalhos relacionados.

Toda figura deve ser mencionada e explicada no texto.

---

# 13. Checklist de consistência técnica

Manter estas regras durante todo o trabalho:

- [x] Informar unidades sempre que necessário.
- [x] Informar convenção de sinais dos esforços.
- [x] Não confundir tração com compressão.
- [x] Não confundir camadas com palitos físicos.
- [x] Não apresentar valores padrão como propriedades medidas experimentalmente.
- [x] Não afirmar que o sistema prevê exatamente a ruptura real da ponte.
- [x] Separar correção do software de validade física do modelo.
- [x] Não descrever funcionalidades que não estejam implementadas.
- [x] Conferir o repositório do software antes de documentar arquitetura ou comportamento.
- [x] Diferenciar claramente FTOOL, anaStruct e resultados produzidos pela ferramenta.

---

# 14. Próximas ações imediatas

Executar nesta ordem:

## Agora

1. [x] conferir o código atual e delimitar as funcionalidades descritas na Metodologia;
2. [x] organizar a caracterização do trabalho e a visão geral da solução;
3. [x] descrever a leitura dos arquivos e a reconstrução do modelo estrutural;
4. [x] detalhar análise, pré-dimensionamento, aplicação web e estratégia de verificação.

## Depois

5. [x] escrever o Capítulo 3 — Trabalhos Relacionados;
6. [x] montar a tabela comparativa dos trabalhos;
7. [x] revisar o código atual do `ftool-parser-python`;
8. [x] reescrever o Capítulo 4 com base na implementação atual;
9. [x] definir os casos utilizados na verificação;
10. [x] executar as comparações e registrar os resultados;
11. [x] escrever o Capítulo 5;
12. [x] escrever o Capítulo 6.

## Por último

13. [x] revisar Introdução e objetivos com base nos resultados;
14. [x] escrever Resumo;
15. [x] escrever Abstract;
16. [x] definir o título final;
17. [x] revisar referências;
18. [x] revisar figuras e tabelas;
19. [x] revisar formatação;
20. [x] compilar o PDF e submeter à revisão da banca.

## Etapa atual — Correções pós-banca (`plano-correcoes-tcc.md`)

Executar por arquivo-fonte com base em `levantamento-anotacoes-banca.md` e `plano-correcoes-tcc.md`:

21. [x] **`documento.tex` e `lib/ufersatex.sty`** (6 itens: `ANN-001`–`ANN-005`, `ANN-007`): corrigido nome do curso para *Interdisciplinar em Tecnologia da Informação* / *Bacharel Interdisciplinar em Tecnologia da Informação* (Capa, Folha de Rosto e Folha de Aprovação), padronizada IES da banca como `(UFERSA)` e mantido o plural ABNT em Lista de Quadros;
22. [x] **`1-pre-textuais/resumo.tex` e `abstract.tex`** (1 item: `ANN-006`): incluído o delineamento inicial de contexto (CP3 / pontes de palitos) e problema atacado antes da apresentação da ferramenta;
23. [x] **`2-textuais/1-introducao.tex`** (5 itens: `ANN-008`–`ANN-012`): inserida nota de rodapé com link do FTOOL, incluída a seção de Justificativa, explicitado o impacto das etapas manuais, adicionado texto introdutório entre `1.2` e `1.2.1` e criada a seção específica `1.4 Uso de ferramentas de inteligência artificial generativa`;
24. [x] **`2-textuais/2-fundamentacao-teorica.tex`** (37 itens: `ANN-013`–`ANN-049`): inseridas citações bibliográficas em todos os trechos marcados com `"referência?"`/`"referências?"` (incluindo Equação 2.1 e notas de rodapé 2 e 3) e esclarecido o escopo da representação bidimensional (`ANN-025`);
25. [x] **`2-textuais/3-trabalhos-relacionados.tex`** (4 itens: `ANN-050`–`ANN-053`): referenciada treliça tipo Warren (`hibbeler2013analise`), aplicado itálico em `Professional Truss Suite` e `framework` e atualizada a fonte do Quadro 1 com `(2026)`;
26. [x] **`2-textuais/4-metodologia.tex`** (45 itens: `ANN-054`–`ANN-098`): inseridos textos introdutórios em `4→4.1` e `4.3→4.3.1`, fundamentada pesquisa aplicada/quantitativa (`gil2022projetos`, `wazlawick2014metodologia`), inseridas referências pendentes (inclusive notas 4–7), aplicado itálico em `parser`, justificada tolerância de `1 mm`, ajustada grafia SI (`metros (m)`, `newtons (N)`, `pascals (Pa)`), corrigidas equações tautológicas para `k_a = EA` e `k_f = EI`, ajustada largura da Tabela 1 com `\resizebox{\textwidth}{!}`, nomeadas e detalhadas técnicas de teste (AVL, particionamento em classes de equivalência, teste metamórfico, oráculo analítico e testes de regressão), documentada a origem da planilha e atualizadas as fontes com `(2026)`;
27. [x] **`2-textuais/5-resultados.tex`** (19 itens: `ANN-099`–`ANN-117`): referenciada disponibilização pública de `ponte.ftl` no GitHub (também no Apêndice A), aplicado itálico em `parser` e `Web Worker`, detalhados os 36 testes automatizados em novo Quadro-resumo (`qua:sintese-testes`), explicada a origem exata da diferença de `0,001 N` (`l = 0,24999997 m` e `EI = 10^-14` na anaStruct), explicado o acréscimo empírico de 5 unidades na planilha, reestruturado fechamento da Seção 5.5, explicitada a contribuição na Seção 5.6 e atualizadas todas as fontes de Figuras, Tabelas e Quadros com `(2026)`;
28. [x] **`2-textuais/6-conclusao.tex`** (4 itens: `ANN-118`–`ANN-121`): inserido parágrafo introdutório entre `6` e `6.1` e aplicado itálico em `Web Worker` e `parser`;
29. [x] **`3-pos-textuais/referencias.bib`**: protegido o agnome `{Vieira Junior}, Niltom` em `rodriguessilva2022trelicadas` (`ANN-014`) e incluídas as 8 novas referências verificadas (`hibbeler2013analise`, `gil2022projetos`, `wazlawick2014metodologia`, `aho2008compiladores`, `bray2017rfc8259`, `whatwg2026workers`, `delamaro2016teste`, `chen2018metamorphic`);
30. [x] **Ficha catalográfica oficial e commit da Rodada 1 (Prof. Alysson)**: ficha catalográfica atualizada (`1-pre-textuais/ficha-catalografica.pdf`), tabela de testes convertida para `Quadro 2` (`qua:sintese-testes`) e entrega commitada em `7c5a0cc`;
31. [x] **Rodada 2 — Revisão do Prof. Me. José Ferdinandy Silva Chagas (`FER-001`–`FER-043`)**: aplicadas todas as 31 ações pendentes e resoluções de conflito (`FER-023`, `FER-040`) em `resumo.tex`, `abstract.tex`, `1-introducao.tex`, `3-trabalhos-relacionados.tex`, `4-metodologia.tex`, `5-resultados.tex` e `6-conclusao.tex` (incluindo reconciliação de `Figura 11` vs. `Tabela 5` para `8647,9` / `17295,8` em `FER-037`, coluna de unidades na `Tabela 3`, rastreabilidade de origem na `Tabela 1` e proposta formal de validação da ferramenta em `6.2`);
32. [x] **Rodada 3 — Considerações da Biblioteca UFERSA (normalização ABNT/depósito)**: ajustados capa (`Curso Bacharelado Interdisciplinar em Tecnologia da Informação`), paginação (Introdução na página 15 descontando a ficha catalográfica), data de defesa (`02 de dezembro de 2026`), recuo deslocado nas palavras-chave/keywords, alinhamento vertical no Sumário (capítulos, seções, Referências e Apêndice na coluna `4em`), travessão em `APÊNDICE A – TÍTULO`, fonte única (Times New Roman para `\texttt` e `\url`), `Fonte: Autoria própria (2026).`, borda preta fina (`0,5 pt`) nas 11 Figuras, alinhamento de legendas e fontes pela largura dos elementos via `\UFERSAfig`/`\UFERSAtab`/`\UFERSAqua`, itálico nos estrangeirismos restantes (`layout`, `tablets` e termos em `arquitetura-web.tex`) e referências (`abnt-etal-list=3`, sobrenomes compostos em caixa alta e *sentence case* nos títulos);
33. [ ] **Recompilação e conferência visual final**: compilar o PDF completo (`pdflatex` + `bibtex` + `makeglossaries-lite` + `pdflatex` ×2), conferir página 15 na Introdução, capa, folha de aprovação, recuo das palavras-chave, Sumário, bordas/alinhamento das Figuras/Tabelas/Quadros e lista de Referências.

---

# 15. Quando surgir dúvida sobre onde colocar um conteúdo

Usar esta regra:

| Pergunta | Capítulo |
| --- | --- |
| Por que este problema importa? | Introdução |
| O que é esse conceito? | Fundamentação teórica |
| O que outros autores fizeram? | Trabalhos relacionados |
| Como este trabalho foi realizado? | Metodologia |
| O que foi obtido? | Resultados |
| O que esses resultados significam? | Resultados e discussão |
| O objetivo foi alcançado? | Conclusão |
| O que poderia ser feito depois? | Trabalhos futuros |

Se um trecho não responder claramente a nenhuma dessas perguntas, verificar se ele realmente precisa estar no TCC.

---

# 16. Histórico de atualizações

## 07/10/2026 — Fundamentação teórica e roteiro

- Mantida a prioridade no Capítulo 2, antes de Trabalhos Relacionados e Metodologia.
- Registrada a ampliação da fundamentação com seções sobre análise estrutural, FTOOL, anaStruct e pré-dimensionamento de barras tracionadas e comprimidas.
- Registrado o ajuste de redação do problema de pesquisa na introdução.
- Registrada a substituição do conteúdo inicial da metodologia por texto provisório; capítulo permanece pendente.
- Preservado o novo modelo deste roteiro, com finalidades, estruturas sugeridas, critérios de conclusão e checklists por capítulo.
- A fundamentação permanece em revisão técnica e bibliográfica, sem ser considerada consolidada.
- Verificação: BibTeX e pdfLaTeX concluídos sem erros; PDF com 32 páginas, sem referências indefinidas no log final. A compilação não substitui a revisão técnica e bibliográfica pendente.
- Configurada a compilação automática com a sequência pdfLaTeX → BibTeX → geração das listas → pdfLaTeX → pdfLaTeX. A etapa de listas usa `makeglossaries-lite`, disponível no MiKTeX e sem dependência de Perl. Lista de siglas gerada com CP3 e UFERSA; avisos de destinos ausentes eliminados na compilação final.
- Sincronizada a lista de abreviaturas com o corpo do texto: ABNT, CP3, FTOOL, NBR e UFERSA. Retiradas as entradas de exemplo TEST e PDF, sem uso nos capítulos. As primeiras menções de CP3 e UFERSA são controladas na introdução; a identificação NBR 7190-1 mantém a forma curta. Revisar essa correspondência quando novos termos forem introduzidos.
- Conferida a geração das cinco entradas na lista e recompilado o PDF sem erros ou avisos de destinos de siglas ausentes. A expansão de FTOOL foi conferida na documentação oficial: https://portal.ftool.com.br/sobre/.
- Alterada a prioridade para o Capítulo 3 — Trabalhos relacionados, conforme orientação do autor. Próxima atividade: selecionar os trabalhos e conferir suas contribuições nas fontes originais. As revisões ainda pendentes da fundamentação foram preservadas no checklist do Capítulo 2.
- Ampliadas as subseções de tração e compressão com equações de tensão, área resistente, esbeltez, raio de giração, momentos de inércia e resistência reduzida por estabilidade. A conferência técnica e bibliográfica dessas formulações permanece pendente; o foco seguinte continua no Capítulo 3.
- Verificada a versão atual com pdfLaTeX, BibTeX e geração das siglas: PDF com 34 páginas, sem erros de compilação, referências indefinidas ou avisos de comandos inválidos em modo matemático no log final.

## 09/10/2026 — Ampliação da fundamentação

- Acrescentada a referência de Hibbeler à discussão da tensão normal em elementos tracionados.
- Ampliada a discussão de compressão com limite de esbeltez, esbeltez relativa, resistência de cálculo e fatores redutores de estabilidade nos dois eixos.
- A conferência das afirmações normativas, das condições de aplicação das equações e dos metadados bibliográficos permanece pendente. A prioridade de escrita continua no Capítulo 3.
- Atualizada a redação do limite de esbeltez e dos parâmetros de compressão, com notação `gamma_w`, explicitação dos valores de `beta_c` e uso das siglas cadastradas para ABNT e NBR. A conferência direta desses critérios na norma permanece pendente.
- Verificação: documento compilado com bibliografia e siglas atualizadas, sem erros ou referências indefinidas no log final; PDF com 35 páginas.
- Explicitado o comportamento conjunto das camadas como hipótese simplificadora e esclarecido o papel dos coeficientes redutores de estabilidade, com citação da norma no trecho correspondente.

### Ponto de retomada após o encerramento da semana

- Iniciar o Capítulo 3 pela seleção e leitura dos trabalhos candidatos, registrando objetivo, método, validação, resultados e diferenças em relação ao TCC.
- Manter abertas as pendências de revisão técnica e bibliográfica da fundamentação. A redação atual não representa conclusão dessas verificações.

## 21/10/2026 — Encerramento dos Trabalhos Relacionados

- Encerrada a redação do Capítulo 3 por orientação do autor, com sete trabalhos, discussão das diferenças em relação à proposta e tabela comparativa.
- Acrescentadas as referências de Sanchez (2026) e Mandal (2026). Registradas também as considerações adicionadas à fundamentação sobre propriedades adotadas, ligações adesivas e limites da comparação computacional.
- Próxima etapa: Metodologia, começando pela conferência do código atual. A conferência integral das fontes não foi refeita nesta etapa; permanece no roteiro de revisão bibliográfica.
- Verificação: pdfLaTeX, BibTeX e geração das siglas concluídos sem erros; PDF com 40 páginas e sem referências indefinidas no log final.

## 21/10/2026 — Redação inicial da Metodologia

- Substituído o texto provisório por uma versão inicial do capítulo, abrangendo o fluxo de processamento, as hipóteses de pré-dimensionamento, a aplicação web e os procedimentos de verificação.
- Em progresso: revisão da metodologia. Conferir as funcionalidades e os critérios descritos no código atual e confrontar as verificações relatadas com os resultados dos testes antes de encerrar o capítulo.

## 28/10/2026 — Diagramas da Metodologia

- Acrescentados os diagramas do fluxo geral de processamento, da interpretação dos arquivos FTL e da arquitetura da aplicação web.
- Centralizadas as equações do documento e incluído o suporte aos diagramas em TikZ.
- Em progresso: revisão da metodologia. Conferir os fluxos apresentados com a implementação atual e verificar as evidências dos testes descritos no capítulo.

## 03/11/2026 — Redação dos Resultados

- Acrescentados os resultados da interpretação FTL, da análise estrutural, do pré-dimensionamento e da aplicação web, com figuras e tabelas comparativas.
- Incluída a comparação com a planilha de dimensionamento original e descrito o procedimento correspondente na metodologia.
- Em progresso: revisão do Capítulo 5. Conferir valores, unidades e correspondência das barras com os arquivos de referência e a planilha; confrontar as afirmações sobre testes com seus resultados e manter explícitas as diferenças entre a análise de uma face e o ensaio da ponte completa.

## 06/11/2026 — Redação das Conclusões

- Redigida a versão inicial das conclusões e dos trabalhos futuros, reunindo os resultados apresentados, as limitações e as possibilidades de continuidade.
- Atualizadas a legenda do resultado de pré-dimensionamento e a imagem da planilha comparativa no Capítulo 5.
- Em progresso: revisão das conclusões. Conferir a correspondência de cada afirmação com os objetivos e as evidências do Capítulo 5, incluindo os parâmetros utilizados na comparação com a planilha.

## 13/11/2026 — Definição do título e consolidação do roteiro

- Definido o título final do trabalho e habilitados os agradecimentos em `documento.tex`.
- Redigidas as versões finais de `dedicatoria.tex` e `agradecimentos.tex`.
- Padronizada a sigla `CP3` como "Competição de Pontes com Palitos de Picolé" em `lista-de-abreviaturas-e-siglas.tex`.
- Atualizados os metadados de `lamberti2025ponte` e `martha2022ftool` em `referencias.bib` e removidas as entradas não citadas (`mendes2018analise` e `martha2025ftool5`).
- Atualizados os checklists de andamento após a conclusão da escrita de todos os capítulos textuais (Capítulos 1 a 6), do Resumo, do Abstract e do Apêndice A.

## 19/11/2026 — Revisão metodológica dos capítulos textuais

- Padronizados os rótulos dos capítulos (`cap:`) e as remissões explícitas na seção de organização do trabalho (`1-introducao.tex`) e no `apendice-a.tex`.
- Alinhada a notação entre a Fundamentação Teórica (`2-fundamentacao-teorica.tex`) e a Metodologia (`4-metodologia.tex`), explicitando a relação $E_{0,05} = 0,8\,E_{c0,m}$, a composição $k_{mod} = k_{mod,1}k_{mod,2}$ e a resistência média à tração paralela às fibras ($f_{t0,m}$), além de eliminar repetições da equação de área da seção composta.
- Adicionado o critério de seleção dos estudos e removido o parágrafo duplicado na síntese comparativa em `3-trabalhos-relacionados.tex`.
- Incluída a caracterização metodológica da pesquisa, a citação explícita à Figura de fluxo geral, a Tabela completa de parâmetros adotados no estudo de caso (`tab:parametros-pre-dimensionamento`) e o detalhamento da correção da referência de comprimento comercial na planilha em `4-metodologia.tex`.
- Acrescentados em `5-resultados.tex` o equilíbrio global das reações de apoio ($1000,000\,\mathrm{N}$ em `n7` e `n8`), a síntese da execução dos 36 testes automatizados da suíte de verificação, a relação de correspondência $\mathrm{m}_i \leftrightarrow \mathrm{m}_{78+i}$ na abertura da seção de pré-dimensionamento e a verificação analítica passo a passo das barras `m4` (compressão, $n=17$ reprova e $n=18$ aprova) e `m8` (tração governada pelo mínimo construtivo de 3 camadas).
- Incluída a resposta direta à questão de pesquisa e a síntese das evidências de verificação em `6-conclusao.tex`.

## 03/12/2026 — Aplicação integral das correções pós-banca

- Extraídas todas as 121 anotações da revisão da banca (`TCC-Atualizado-revAlyssonMilanez.pdf`, em 53 das 80 páginas) no levantamento página a página `levantamento-anotacoes-banca.md` e consolidadas 1:1 em `plano-correcoes-tcc.md`.
- Aplicadas integralmente as correções correspondentes nos arquivos `documento.tex`, `lib/ufersatex.sty`, `1-pre-textuais/resumo.tex`, `1-pre-textuais/abstract.tex`, capítulos 1 a 6 (`2-textuais/`), `3-pos-textuais/apendices/apendice-a.tex` e `3-pos-textuais/referencias.bib`.
- Verificação automatizada de integridade LaTeX aprovada: zero referências cruzadas órfãs, zero figuras/tabelas/quadros sem citação, zero chaves BibTeX faltantes ou não utilizadas, zero ocorrências sem itálico de `parser`/`Web Worker`/`framework` no texto corrido e zero legendas `\fonte` sem `(2026)`.
- Pendente apenas a recompilação no editor LaTeX para inspeção visual final do PDF e substituição da ficha catalográfica oficial.

## 07/12/2026 — Aplicação integral das correções da revisão do Prof. Ferdinandy (`FER-001`–`FER-043`)

- Extraídas todas as 43 anotações de `TCC Joaquim.pdf` (23 páginas marcadas, incluindo comentários digitados, marcações manuscritas `[REF]`/`[R]` e destaques visuais) em `levantamento-anotacoes-banca.md` e cruzadas 1:1 com o commit `7c5a0cc` em `plano-correcoes-tcc.md` (12 já atendidos, 14 parciais, 15 novos e 2 conflitantes).
- Aplicadas integralmente as 31 ações de edição e resoluções de conflito (`FER-023` e `FER-040`) em `1-pre-textuais/resumo.tex`, `1-pre-textuais/abstract.tex`, `2-textuais/1-introducao.tex`, `2-textuais/3-trabalhos-relacionados.tex`, `2-textuais/4-metodologia.tex`, `2-textuais/5-resultados.tex` e `2-textuais/6-conclusao.tex`.
- Destaques aplicados: uniformização do TCC em **verificação computacional** e **caso de aplicação ilustrativo** (`FER-023`), inversão meio–fim do objetivo geral (`FER-040`), método científico em quatro fases e rastreabilidade completa dos parâmetros na Tabela 1 (`FER-022`, `FER-025`, `FER-028`), processamento 100% *client-side* (`FER-002`), reformulação arquitetural da Seção 4.6.3 (`FER-029`), coluna de unidades na Tabela 3 (`FER-035`), reconciliação numérica entre a Figura 11 (`8647,9` / `17295,8`) e a Tabela 5 (`FER-037`) e proposta explícita de validação empírica e experimental da ferramenta em `6.2 Trabalhos futuros` (`FER-043`).

## 11/12/2026 — Ajustes finais de normalização da Biblioteca UFERSA

- Aplicadas todas as 13 considerações de normalização da Biblioteca UFERSA em `documento.tex`, `lib/ufersatex.sty`, `lib/preambulo.tex`, `3-pos-textuais/referencias.bib`, `lib/figuras/arquitetura-web.tex`, `2-textuais/3-trabalhos-relacionados.tex`, `2-textuais/4-metodologia.tex` e `2-textuais/5-resultados.tex`.
- Capa atualizada para `Curso Bacharelado Interdisciplinar em Tecnologia da Informação`, folha de aprovação preenchida com `02 de dezembro de 2026` e ficha catalográfica descontada da contagem de folhas para a Introdução iniciar na página 15.
- Padronizados fonte única (Times New Roman em `\texttt` e `\url`), recuo deslocado nas palavras-chave/keywords, alinhamento uniforme na coluna `4em` no Sumário (incluindo `REFERÊNCIAS` e `APÊNDICE A – TÍTULO`), bordas pretas finas (`0,5 pt`) nas 11 Figuras, alinhamento de legendas e fontes pela largura das ilustrações/tabelas/quadros (`\UFERSAfig`/`\UFERSAtab`/`\UFERSAqua`), `Fonte: Autoria própria (2026).`, itálico em `layout`, `tablets` e termos em inglês do diagrama `arquitetura-web.tex`, e referências ABNT com `abnt-etal-list=3`, sobrenomes compostos com agnome (`Vieira, Junior`; `Timoteo, Júnior`) e títulos/subtítulos em *sentence case*.
