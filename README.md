# Automa-o-do-GetORF

Fluxo automatizado para extrair ORFs (open reading frames) de ≥ 100 aminoácidos que iniciam em metionina (ATG) a partir dos contigs de clusters de elementos de transposição (TEs), usando o getorf (EMBOSS) no terminal Linux.

O fluxo foi pensado para saídas do RepeatExplorer, em que cada cluster tem um arquivo de contigs (Cluster N.txt) e um arquivo de single sequences.

Sumário
Por que buscar ORFs na identificação de TEs
Por que automatizar
O que é o getorf
Requisitos
Estrutura de pastas esperada
Uso
Nomes das ORFs na saída
Variações
Limitações e cuidados
Solução de problemas
Próximos passos
Por que buscar ORFs na identificação de TEs

Elementos de transposição autônomos carregam os genes que codificam a maquinaria da própria transposição: transcriptase reversa, integrase e RNase H nos retrotransposons LTR, ou transposase nos transposons de DNA. Um elemento íntegro é aquele que ainda conserva essas regiões codificantes abertas e contínuas. Com o tempo, as cópias acumulam mutações, stop codons, deleções e mudanças de fase de leitura, e viram cópias degeneradas ou não autônomas, incapazes de se mover sozinhas.

Por isso a ORF funciona como um sinal inicial de integridade: uma ORF longa e contínua, que codifica a proteína esperada, indica que o elemento pode estar ou ter estado ativo. Isso permite:

Distinguir cópias íntegras de degeneradas: regiões com ORF longa e sem interrupções são candidatas a cópias funcionais, e regiões fragmentadas por stop codons sugerem elementos antigos e inativos.
Classificar o elemento: os domínios codificados, e a ordem em que aparecem, indicam a superfamília (por exemplo, Gag e Pol em LTR, ou conjuntos próprios em Helitrons e Mavericks).
Quantificar e comparar: com o processo padronizado, dá para estimar quantos clusters têm potencial codificante, comparar espécies e priorizar elementos para análise detalhada.
Por que automatizar

Mesmo em sequenciamento de baixa cobertura, um genoma gera centenas de clusters e milhares de contigs. A busca manual não escala e não é reprodutível. Um fluxo automatizado dá:

Consistência: todos os clusters passam pelos mesmos critérios (100 aa, início em ATG).
Rastreabilidade: cada ORF mantém no nome o cluster e o contig de origem.
Reprodutibilidade: para mudar um critério (por exemplo, 80 aa), basta alterar uma linha e rodar de novo. O método também fica documentado para artigos e apresentações.
Escalabilidade: novos clusters ou novas montagens entram sem retrabalho.
Detecção de problemas: as conferências automáticas (nomes duplicados, contagem de ORFs antes e depois do filtro) pegam erros que passariam despercebidos em uma checagem manual.
O que é o getorf

Programa do pacote EMBOSS que encontra ORFs em sequências de nucleotídeos. Ele varre os 6 frames de leitura (3 em cada fita) e extrai as regiões que podem codificar proteína, com tamanho mínimo definido pelo usuário. A saída pode ser a proteína traduzida ou a sequência nucleotídica.

Principais parâmetros:

Parâmetro	Função
-sequence	arquivo FASTA de entrada
-outseq	arquivo de saída
-minsize	tamanho mínimo da ORF, em nucleotídeos (100 aa = 300 nt)
-find	o que extrair (ver abaixo)
-table	código genético (padrão: tabela 1)

Opções do -find (confirme com getorf -help na sua versão):

Valor	Saída
0 (padrão)	tradução entre stop codons
1	tradução entre START (ATG) e STOP
2	nucleotídeos entre stop codons
3	nucleotídeos entre START e STOP
4 a 6	regiões flanqueadoras de START ou STOP
Requisitos
Linux (testado em Ubuntu); no Windows, use o WSL
EMBOSS ≥ 6.6
