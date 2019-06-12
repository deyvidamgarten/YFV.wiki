Welcome to the YFV wiki!
Procedimentos para análise dos dados NGS brutos do sequenciamento de genoma completo de YFV

*Input*: Pasta com os arquivos que possuem o script feito.

#### 1. Mapear genoma humano - remover contaminantes

Usar os dados gerados pelo cutadapt (forward e reverse) para realizar esta etapa. 
(pode ser que o notebook não aguente rodar pois, o genoma humano é muito grande)
```
bwa mem -t 12 /stgisilon_reference/basespace_hg19/Homo_sapiens/UCSC/hg19/FASTA/genome.fa passedQC/SNS_VIROMA_R1.good.fastq passedQC/SNS_VIROMA_R2.good.fastq | samtools view -b > human_mapped/bwa_mapped_human.bam
```

Antes, fazer download da ref do genoma humano. Vá até a pasta que você deseja salvar e digite
```

curl --output ./human_genome.fasta.gz http://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz
```

#### 2. Filtrar reads unmapped em ambos os pares

```
samtools view -u -f 12 -F 256 bwa_mapped_human.bam > bwa_mapped_human_unmapped.bam
```

#### 3. Extrair FASTQ do arquivo BAM

```
bamToFastq -bam unmapped.bam -fq1 unmapped_reads1.fastq -fq2 unmapped_reads2.fastq
```

#### 4. Mapeamento dos reads com bwa

Indexar a referência

Baixar a referência no Blast. A referência a ser usada depende do seu objetivo.
```
bwa index reference/$REFERNCE.fasta
```
Alinhamento

Para o alinhamento, inserimos o nome da referência, da sequência R1 e R2 (nomes dados após o cutadapt) e na parte depois de "-> mapped" colocamos o nome que queremos dar para a amostra e para a referência em formato .bam
```
bwa mem -t 12 reference/YFV_ref.fasta passedQC/$Sample_cutadapt_R1.fastq passedQC/$Sample_cutadapt_R2.fastq | samtools view -b > mapped/$SAMPLE_mapped_$REFERENCE.bam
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
freebayes -f reference/$REFERENCE.fasta -b mapped/$SAMPLE_mapped_$REFERENCE_clean.bam_sorted.bam -v variants/variants_${FILE}.vcf -p 4 -F 0.1
```