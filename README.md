# Boatos em Rede: propagação de fake news com agentes inteligentes

## Autor

**Victor Emanuel Souza de Oliveira**  
Matrícula: **2377436**

## Definição da atividade

Esta atividade consiste em construir e analisar uma sociedade artificial formada por eleitores representados como agentes conectados em uma rede social. Os agentes compartilham uma notícia falsa e podem acreditar nela, compartilhá-la ou questionar sua veracidade. A partir das regras individuais de cada agente, observa-se o comportamento coletivo da propagação do boato.

O objetivo é compreender como mecanismos de desinformação se espalham em diferentes estruturas de rede e avaliar, por meio de experimentos computacionais, intervenções utilizadas no combate às fake news.

## Partes-chave da atividade

- **Modelagem baseada em agentes:** cada eleitor é um agente que percebe o ambiente da rede e toma decisões simples de acordo com probabilidades previamente definidas.
- **Estados dos agentes:** os eleitores podem estar suscetíveis ao boato, atuar como espalhadores ou tornar-se céticos.
- **Estruturas de rede:** os experimentos comparam redes aleatórias, redes de mundo pequeno e redes sem escala, incluindo o efeito de influenciadores com muitos contatos.
- **Parâmetros de propagação:** probabilidades de acreditar, compartilhar, checar fatos e desistir controlam o comportamento individual dos agentes.
- **Intervenções:** são avaliadas a checagem de fatos, o limite de encaminhamento e o letramento midiático.
- **Experimentos:** são comparados cenários com diferentes estruturas de rede, pontos de início do boato e estratégias de combate à desinformação.
- **Medida principal:** o alcance representa a porcentagem da população que chegou a acreditar no boato.
- **Análise crítica:** os resultados são relacionados a casos reais de desinformação, às limitações da simulação e às propostas práticas para reduzir boatos em redes sociais.

## Ferramentas utilizadas

- Python
- Mesa
- NetworkX
- Pandas
- Matplotlib
- Google Colab

## Entrega

O trabalho é desenvolvido no notebook `boatos_em_rede_ALUNO.ipynb`. O arquivo deve ser executado completamente, contendo os experimentos, gráficos, registros e respostas às questões discursivas da atividade.
