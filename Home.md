Welcome to the EPP622_Test2_rkraus5 wiki!

# Test #2 Documentation

## 1. Set Up
To make a personal analysis directory, navigate from your home directory to the `/pickett_sphinx/teaching/EPP622_2024/test2/analysis` directory:
```
cd ../../pickett_sphinx/teaching/EPP622_2024/test2/analysis
```
Make a personal folder for your analyses and change into it:
```
mkdir rkraus5
cd rkraus5
```

## 2. Quality Check
In this step, we will be running `fastqc` on the raw sequence data to check sequence data quality.

Create a directory within `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5` for the `fastqc` analysis and change into it:
```
mkdir 1_fastqc
cd 1_ fastqc
```
Create symbolic links to the raw data:
```
ln -s ../../../raw_data/*.fastq .
```
Load `fastqc` from Spack:
```
spack load fastqc
```
Now, we can run the program. Using a wildcard (*) tells the program to run on all four of the `.fastq` files in your directory:
```
fastqc *.fastq
```
To inspect the `.html` output files, secure copy them to your personal device:
```
scp rkraus5@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5/1_fastqc/\*html .
```

## 3. Trimming
In this step, we will use `skewer` to detect and remove adapter sequences and trim sequences based on phred quality scores.

First, create a folder within your personal analysis directory for the `skewer` analysis and change into it:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5
mkdir 2_skewer
cd 2_skewer
```
Create symbolic links to the raw data:
```
ln -s ../../../raw_data/*.fastq .
```
We will use a for loop to run `skewer` on all `.fastq` files at once:
```
for file in *fastq
do
basename=$(echo "$file" | sed 's/.fastq//g')
/sphinx_local/software/skewer/skewer \
-t 2 -l 95 -Q 30 \
-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
$file -o $basename
done
```
Now we can re-run `fastqc` on the trimmed files to double-check that it worked properly!
```
spack load fastqc
fastqc *trimmed.fastq
```
To inspect the output files, secure copy them to your personal device:
```
scp rkraus5@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5/2_skewer/\*html .
```
## 4. Read Mapping
In this step, we will be mapping our reads to the *Solenopsis invicta* reference genome using `bwa`.

First, create a folder within your personal analysis directory for the `bwa` analysis and change into it:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5
mkdir 3_bwa
cd 3_bwa
```
Next, make a new directory within your `3_bwa` directory for the *S. invicta* genome and index files, and then symbolically link these files in this new directory:
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```
Then, change back into your `3_bwa` directory and create symbolic links to the trimmed `.fastq` files in your `2_skewer` directory:
```
cd ../
ln -s ../2_skewer/*trimmed.fastq .
```
Now, load `bwa` and `samtools` using `spack`:
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```
Before running the programs, we will first create a script using `nano`:
```
nano bwa.sh
```
Now, we can write a for loop to run `bwa` for each trimmed `.fastq` file and pipe the output to `samtools` to convert it into a BAM file:
```
for file in *fastq
do
basename=$(echo "$file" | sed 's/-trimmed.fastq//')
bwa mem -t 10 \
solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
$file \
| samtools sort -@ 10 -m 4G \
-o $basename.sorted.bam
done
```
Then, to run the script:
```
bash bwa.sh
```
Now, we can extract stats from the sorted.bam files using `samtools flagstat` and redirect that output to a new file. The files can then be viewed with `cat`:
```
for file in *bam
do
samtools flagstat $file > $file.stats
done
```
## 5. Adding Read Groups
In order to call variants, we need to first add read group information to our sorted BAM files using GATK's `AddOrReplaceReadGroups` tool. Make sure that you are still in the `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5/3_bwa` directory:
```
for file in *sorted.bam
do
basename=$(echo "$file" | sed 's/.sorted.bam//')
/pickett_shared/software/gatk-4.2.6.1/gatk \
AddOrReplaceReadGroups \
--INPUT $file \
--OUTPUT $basename.sorted.RG.bam \
--RGSM $basename \
--RGLB $basename \
--RGPL ILLUMINA \
--RGPU $basename
done
```
Now that we have our sorted BAM files with read groups, we will create an index with `samtools index`:
```
spack load samtools@1.15.1

for file in *sorted.RG.bam
do
samtools index $file
done
```
## 6. Calling Variants
In this step, we will be using GATK's `HaplotypeCaller` to call variants for each set of reads on only one chromosome. 

First, create a new directory for the `gatk` analysis and change into it:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5
mkdir 4_gatk
cd 4_gatk
```
Next, create symbolic links to all of the files we need. This includes the `.sorted.RG.bam` files and their indexes, as well as some relevant reference genome files:
```
ln -s $(readlink -e ../3_bwa/*sorted.RG.*) .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
```
Now we can call variants on each sample using GATK's `HaplotypeCaller`:
```
for file in *sorted.RG.bam
do
basename=$(echo "$file" | sed 's/.sorted.RG.bam//')
/pickett_shared/software/gatk-4.2.6.1/gatk \
--java-options "-Xmx4G" \
HaplotypeCaller \
-R solenopsis_invicta_genome.fa.gz \
-I $file \
-O $basename.NC_052664.1.vcf \
-bamout $basename.sorted_NC_052664.1.RG.realigned.bam \
-L NC_052664.1
done
```
Then, we can use `bcftools` to see how many SNPs and indels were called for each sample. Then, use `nano` to inspect the resulting files:
```
spack load bcftools

for file in *vcf
do
bcftools stats $file > $file.stats.txt
done
```
## 7. Genomic VCFs
In this step, we will be using `HaplotypeCaller` to generate GVCF files for each sample, combining these files with `CombineGVCF`, calling variants on the entire genome, and finally filtering the variants.

First, create a new directory for this analysis and change into it:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5
mkdir 5_gvcf
cd 5_gvcf
```
Next, symbolically link all of the necessary files in this new directory:
```
ln -s $(readlink -e ../3_bwa/*sorted.RG.*) .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict .
```
Then we can use `HaplotypeCaller` to generate GVCF files:
```
for file in *sorted.RG.bam
do
basename=$(echo "$file" | sed 's/.sorted.RG.bam//')
/pickett_shared/software/gatk-4.2.6.1/gatk \
--java-options "-Xmx4G" \
HaplotypeCaller \
-R solenopsis_invicta_genome.fa.gz \
-I $file \
-O $basename.g.vcf \
-ERC GVCF
done
```
Before we can call variants on the group of files, we need to combine the GVCFs into one file using GATK's `CombineGVCFs`. First, create a file that lists all of the samples that we will provide to GATK:
```
ls *.g.vcf > sample.list
```
Then we can run `CombineGVCFs`:
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
CombineGVCFs \
-R solenopsis_invicta_genome.fa.gz \
--variant sample.list \
-O solenopsis_combined.g.vcf
```
Now, we can calculate the genotypes from the combined GVCF file using GATK's `GenotypeGVCFs`:
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
GenotypeGVCFs \
-R solenopsis_invicta_genome.fa.gz  \
-V solenopsis_combined.g.vcf \
-O solenopsis_combined.vcf
```
We can use `bcftools` to calculate stats on the `.vcf` file, and then view the file with `nano` to see how many SNPs were called:
```
spack load bcftools

bcftools stats solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt

nano solenopsis_combined.vcf.stats.txt
```
## 8. Filtering
In this last step, we will be filtering the variants called across the entire genome and only keeping the sites which are likely to be real.

First, make a new directory for filtering and change into it:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5
mkdir 6_filter
cd 6_filter
```
Next, symbolically link the reference genome and combined VCF files from the last step:
```
ln -s $(readlink -e ../5_gvcf/solenopsis_invicta_genome*) .
ln -s $(readlink -e ../5_gvcf/solenopsis_combined.vcf*) .
```
Then we can use GATK's `VariantFiltration` to filter the SNPs and INDELs according the the suggested filters from Broad Institute:
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
VariantFiltration \
-R solenopsis_invicta_genome.fa.gz  \
-V solenopsis_combined.vcf \
-O solenopsis_combined.GATKfilters.vcf \
--filter-name "QD_filter" --filter-expression "QD < 2.0" \
--filter-name "FS_filter" --filter-expression "FS > 60.0" \
--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```
Finally, we can use `bcftools stats` to see how many sites passed our filter and view the resulting file with `nano`:
```
spack load bcftools

bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf > solenopsis_combined.GATKfilters.vcf.stats.txt

nano solenopsis_combined.GATKfilters.vcf.stats.txt
```