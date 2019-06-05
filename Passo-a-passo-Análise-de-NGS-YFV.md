Welcome to the YFV wiki!
Procedimentos para análise dos dados NGS brutos do sequenciamento de genoma completo de YFV

*Input*: Arquivos fastq.gz brutos de sequenciamento.

#### 1. Criar estrutura de pastas

Criar as pastas onde irão ficar salvas as sequências em formato fastaq e as análises realizadas. 
```
mkdir fastq reference mapped passedQC variants
```
Copiar os dados brutos (.fastqc.gz) da pasta do sequenciador para a pasta *fastq*
Esses dados brutos já estão organizados em uma pasta para cada sequência (R1 e R2)
```
mv $FIL1 fastq/
mv $FILE2 fastq/
```

#### 2. Verificar a qualidade do sequenciamento

verificar a qualidade pois, a partir dela poderemos definir o melhor valor para o -q; 
vamos definir em qual posição que irá trimmar os reads (para isso usamos o u e o U pois, são reads pareados e o "u"sozinho é apenas para reads não pareados); 
definir qual o tamanho mínimo de bases aceitas para a montagem da sequência.
```
fastqc fastq/${FILE1}.fastq.gz fastq/${FILE2}.fastq.gz --outdir=passedQC/
```
Verificar o arquivo HTML em passedQC

#### 3. Filtros de qualidade e trimagem

Usaremos os parâmetros escolhidos no item anterior e usaremos o cutadapt para filtrar o que queremos e realizar a trimagem. 
```
cutadapt -q 30,30 -m 50 --max-n 0 -u 9 -u -5 -U 9 -U -5 -o passedQC/${FILE1}_cutadapt.fastq -p passedQC/${FILE2}_cutadapt.fastq fastq/${FILE1}.fastq.gz fastq/${FILE2}.fastq.gz > passedQC/summary_cutadapt.log
```

#### 4. Mapeamento dos reads com bwa

Indexar a referência

```
bwa index reference/$REFERNCE.fasta
```
Alinhamento
```
bwa mem -t 12 reference/HCV_1AI.fasta passedQC/HCV1A_cutadapt_R1.fastq passedQC/HCV1A_cutadapt_R2.fastq | samtools view -b > mapped/$SAMPLE_mapped_$REFERENCE.bam
```

#### 5. Limpeza e ordenação dos alinhamentos com Samtools
Remoção de reads com alinhamento secundário, suplementar, com qualidade de mapeamento < 30 ou não mapeados:
```
samtools view -F 800 -F 100 -F 4 -q 30 -b mapped/$SAMPLE_mapped_$REFERENCE.bam > mapped/$SAMPLE_mapped_$REFERENCE_clean.bam
```
Ordenar BAM
```
samtools sort mapped/$SAMPLE_mapped_${REFERENCE}_clean.bam > mapped/$SAMPLE_mapped_$REFERENCE_clean.bam_sorted.bam
```
Indexar BAM
```
samtools index mapped/$SAMPLE_mapped_${REFERENCE}_clean.bam_sorted.bam
```

#### 6. Chamada de variantes com FreeBayes
```
freebayes -f reference/$REFERENCE.fasta -b mapped/$SAMPLE_mapped_$REFERENCE_clean.bam_sorted.bam \
-v variants/variants_${FILE}.vcf -p 4 -F 0.1
```