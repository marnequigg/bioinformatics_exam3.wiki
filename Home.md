# Bioinformatics Exam 3: Annotation!

For this project, I am going to help Zane with gene annotation of the male greenish ash genome (_Fraxinus pennsylvanica_), which is individual pe-62. 

**Deliverables**: wiki documentation, stats table (nucleotide vs. protein completeness), basic annotation summary (gene count, mean gene length, mean exons per gene), and reflection.

**Working directory**: `/lustre/isaac24/scratch/mquigg1/green_ash_male_annotation`
*I will move this to UTK0032 when we free up storage.

## Input information
Citation for the genome publication: Zane's brain/notes

Path to genome:

Path to RNAseq:

## Tools used
[RAGNAROK](https://github.com/ryandkuster/ragnarok)

## Ragnarock Gene Annotation
```
#!/bin/bash
#SBATCH -J ragnarok
#SBATCH -A acf-utk0032
#SBATCH --partition=long
#SBATCH --qos=long
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --time=5-00:00:00
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J

SCRATCHDIR=< path to a directory to store singularity cache >

export NXF_OPTS="-Xms500M -Xmx2G"
export NXF_ANSI_LOG=false
SCRATCHDIR= <path to scratch for singularity>

nextflow run ~/nextflow/ragnarok/main.nf \
    --publish_dir     < path to results location > \
    --genome          < path to genome in fasta > \
    --cds             < path to cds fasta file > \
    --protein         < path to protein (aa) fasta file > \
    --ill             < path to directory that immediately contains all R1/R2 fastqs > \
    --pb              < path to directory that immediately contains all long read fastqs > \
    --mask_helixer    < true or false or consensus > \
    --mask_tool       < edta or hite > \
    --skip_qc         < bool > \
    --skip_trim       < bool > \
    --nlrs            < bool > \
    --ipscan          < path to interproscan directory > \
    --genemark        < path to prepared genemark directory (see `optional files` section) > \
    --design          < tsv file with expected gff files and weights for mikado > \
    --scoring         < path to mikado scoring file (e.g., plant.yaml) > \
    --homology        < path to homology fasta file (e.g., uniprot for you phylum )> \
    -profile slurm,custom \
    -resume
```

## Conceptual Questions
Where do your nucleotide and protein compleasm results disagree? What does a gene that is complete at the nucleotide level but missing or fragmented at the protein level tell you — about your assembly, about Helixer, or about both?
How reasonable does your Helixer annotation look? Use your gene count and structure summary, compared against the published annotation for your species, to support your answer.
How could you use the assembly and the annotation together in your own research? Be specific about the question you would ask and which output you would actually need.


