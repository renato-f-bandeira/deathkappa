Avaliação de Acurácia Temática e Matriz Populacional
Thematic Map Accuracy Assessment & Population Error Matrix Calculator
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Acessar%20Calculadora-1d586b?style=for-the-badge&logo=github)
![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg?style=for-the-badge)
> 🔗 **Acesse a ferramenta online / Live Web Tool:**  
> **[https://renato-f-bandeira.github.io/deathkappa/](https://renato-f-bandeira.github.io/deathkappa/)**
---
🇧🇷 Português
Sobre a Ferramenta
Calculadora web interativa e independente (client-side, processamento 100% local no navegador) desenvolvida para avaliação de acurácia de mapeamentos temáticos em Sensoriamento Remoto e Geoprocessamento.
A aplicação elimina a necessidade de reconstruir planilhas eletrônicas sempre que o número de classes temáticas ($J$) muda, convertendo automaticamente matrizes de confusão amostrais ($n_{ij}$) em matrizes populacionais estimadas não-enviesadas ($p_{ij}$) e particionando o erro de classificação conforme as bases matemáticas propostas por Pontius Jr. & Millones (2011) e Pontius Jr. & Santacruz (2014).
Principais Funcionalidades
Matriz Dinâmica ($J \times J$): Redimensionamento instantâneo entre 2 e 40 classes sem perda dos valores já preenchidos, com edição livre dos nomes das classes.
Conversão Populacional Estratificada ou Direta: Ponderação pela área ou número total de pixels ($N_i$) de cada classe mapeada (amostragem aleatória estratificada) ou cálculo direto sobre contagens amostrais ($p_{ij} = n_{ij} / n_{\text{total}}$).
Integração Direta com Excel: Importação via `Ctrl+V` diretamente nas células da matriz (ou via modal TSV/CSV) e exportação formatada para colagem imediata em planilhas e relatórios, além de download em `.csv` (padrão UTF-8).
Partição Completa dos Componentes de Discordância:
Concordância Total ($C$) e Coeficiente Kappa Padrão ($\kappa_{\text{standard}}$);
Discordância de Quantidade ($Q$) e Alocação ($A$);
Decomposição da Alocação em Troca entre Pares (Exchange, $E$) e Deslocamento (Shift, $S$);
Matriz triangular de confusão recíproca entre pares de classes ($\epsilon_{ij}$);
Métricas por classe: Erro de Omissão, Erro de Inclusão (Comissão), Acurácia do Produtor, Acurácia do Usuário e direção do viés de quantidade ($c > r$ ou $c < r$).
---
Resumo Metodológico
1. Matriz de Erro Populacional Estimada (Pontius Jr. & Millones, 2011)
Para um delineamento amostral estratificado onde as linhas ($i$) representam as classes do mapa avaliado e as colunas ($j$) representam os dados de referência validados, a proporção populacional não-enviesada $p_{ij}$ da área de estudo é estimada por:
$$p_{ij} = \left( \frac{n_{ij}}{\sum_{j=1}^{J} n_{ij}} \right) \left( \frac{N_i}{\sum_{k=1}^{J} N_k} \right)$$
Onde $n_{ij}$ é o número de pontos amostrais classificados como $i$ e validados como $j$, e $N_i$ é a área total ou quantidade de pixels da classe $i$ no mapa.
2. Quantidade e Alocação (Pontius Jr. & Millones, 2011)
A partir das marginais da referência ($p_{+g} = \sum_{i=1}^{J} p_{ig}$) e do mapa classificado ($p_{g+} = \sum_{j=1}^{J} p_{gj}$):
$$q_g = |p_{+g} - p_{g+}| \quad \Longrightarrow \quad Q = \frac{\sum_{g=1}^{J} q_g}{2}$$
$$a_g = 2 \min(p_{+g} - p_{gg}, ; p_{g+} - p_{gg}) \quad \Longrightarrow \quad A = \frac{\sum_{g=1}^{J} a_g}{2}$$
$$C = \sum_{g=1}^{J} p_{gg} \quad \text{e} \quad D = 1 - C = Q + A$$
3. Troca (Exchange) e Deslocamento (Shift) (Pontius Jr. & Santacruz, 2014)
A discordância de alocação ($A$) é subdividida em confusões recíprocas entre pares de classes (Exchange) e confusões não-recíprocas em cascata (Shift):
$$d_g = (p_{+g} + p_{g+}) - 2p_{gg}$$
$$\epsilon_{ij} = 2 \min(p_{ij}, ; p_{ji}) \quad \text{para } i > j$$
$$e_g = 2 \left[ \left( \sum_{i=1}^{J} \min(p_{ig}, ; p_{gi}) \right) - p_{gg} \right] \quad \Longrightarrow \quad E = \frac{\sum_{g=1}^{J} e_g}{2}$$
$$s_g = d_g - q_g - e_g \quad \Longrightarrow \quad S = \frac{\sum_{g=1}^{J} s_g}{2}$$
Resultando na identidade global:
$$D = Q + A = Q + E + S$$
---
🌐 English
Overview
An interactive, standalone client-side web calculator for thematic map accuracy assessment in Remote Sensing and GIS.
Built as a zero-dependency single-page application, it dynamically scales to any number of categories ($J$), converts stratified sample confusion matrices ($n_{ij}$) into unbiased estimated population error matrices ($p_{ij}$) using mapped class areas/pixel counts ($N_i$), and computes all agreement and disagreement components established by Pontius Jr. & Millones (2011) and Pontius Jr. & Santacruz (2014).
Key Outputs
Global Summary: Reference points, total hits, Standard Kappa ($\kappa_{\text{standard}}$), Overall Agreement ($C$), Quantity Disagreement ($Q$), Allocation Disagreement ($A$), Exchange ($E$), and Shift ($S$).
Category-Level Diagnostics: Unbiased Omission Error, Commission/Inclusion Error, Producer's Accuracy, User's Accuracy, category components ($q_g, a_g, e_g, s_g$), and quantity bias direction ($c > r$ overestimation vs. $c < r$ underestimation).
Pairwise Exchange Matrix ($\epsilon_{ij}$): Lower-triangular contingency breakdown revealing which specific pairs of categories account for the largest mutual confusions.
---
📚 Referências Principais / Key References
Ao utilizar os indicadores calculados por esta ferramenta em publicações científicas, recomenda-se citar os artigos originais da metodologia:
Pontius Jr., R. G., & Millones, M. (2011). Death to Kappa: birth of quantity disagreement and allocation disagreement for accuracy assessment. International Journal of Remote Sensing, 32(15), 4407–4429. https://doi.org/10.1080/01431161.2011.552923
Pontius Jr., R. G., & Santacruz, A. (2014). Quantity, exchange, and shift components of difference in a square contingency table. International Journal of Remote Sensing, 35(21), 7543–7554. https://doi.org/10.1080/2150704X.2014.969814
Formato BibTeX
```bibtex
@article{pontius2011death,
  title={Death to Kappa: birth of quantity disagreement and allocation disagreement for accuracy assessment},
  author={Pontius Jr, Robert Gilmore and Millones, Marco},
  journal={International Journal of Remote Sensing},
  volume={32},
  number={15},
  pages={4407--4429},
  year={2011},
  publisher={Taylor \& Francis},
  doi={10.1080/01431161.2011.552923}
}

@article{pontius2014quantity,
  title={Quantity, exchange, and shift components of difference in a square contingency table},
  author={Pontius Jr, Robert Gilmore and Santacruz, Al{\'\i}},
  journal={International Journal of Remote Sensing},
  volume={35},
  number={21},
  pages={7543--7554},
  year={2014},
  publisher={Taylor \& Francis},
  doi={10.1080/2150704X.2014.969814}
}
```
