Welcome to the EPP622_Test2_rkraus5 wiki!

# Test #2 Documentation

## 1. Set Up
### Making a personal directory
Navigate from your home directory to the `/pickett_sphinx/teaching/EPP622_2024/test2/analysis` directory:
```
cd ../../pickett_sphinx/teaching/EPP622_2024/test2/analysis
```
Make a personal folder for your analyses:
```
mkdir rkraus5
cd rkraus5
```

## 2. Quality Check
In this step, we will be running `fastqc` on the raw sequence data to check sequence data quality.

Create a directory within `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5` for the `fastqc` analysis:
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
Now, we can run the program. Using a wildcard (*) tells the program to run on all 4 of the `.fastq` files in your directory:
```
fastqc *.fastq
```
To inspect the `.html` output files, secure copy them to your personal device:
```
scp rkraus5@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5/1_fastqc/\*html .
```

## 3. Trimming
In this step, we will use `skewer` to detect and remove adapter sequences and trim sequences based on phred quality scores.

First, create a folder within your personal analysis directory for the `skewer` analysis:
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5
mkdir 2_skewer
cd 2_skewer
```
Create symbolic links to the raw data:
```
ln -s ../../../raw_data/*.fastq .
```
We will use a for loop to run `skewer` on all .fastq files at once:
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
Now we can re-run 'fastqc' on the trimmed files to double-check that it worked properly!
```
spack load fastqc
fastqc *trimmed.fastq
```
To inspect the output files, secure copy them to your personal device:
```
scp rkraus5@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/rkraus5/2_skewer/\*html .
```
## 4. Read Mapping

## 5. Adding Read Groups

## 6. Calling Variants