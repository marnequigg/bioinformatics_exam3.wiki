# Bioinformatics Exam 3: Annotation!

For this project, I am going to help Zane with genome annotation of a blue ash using SwissProt (Viridiplantae) and Ragnarok. This will help us understand what best practices are for which protein evidence to use in annotation. Is a well-documented database or RNA from that organism better for gene annotation?

**Deliverables**: wiki documentation, stats table (nucleotide vs. protein completeness), basic annotation summary (gene count, mean gene length, mean exons per gene), and reflection.

## Set Up

**Working directory**: `/lustre/isaac24/scratch/mquigg1/blue_ash_annotation`
*I will move this to UTK0032 when we free up storage.

### Input information
Citation for the genome publication: Zane's brain/notes

Path to the data: `/lustre/isaac24/proj/UTK0032/TSIP_ash/QUAD-15_Reannotation_Marne`

### Tools used
[RAGNAROK](https://github.com/ryandkuster/ragnarok)

### Building the SwissProt Database

Download the files:
```
mkdir 00.protein_refs
wget -O 00.protein_refs/uniprot_sprot.fasta.gz ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.fasta.gz
gunzip 00.protein_refs/uniprot_sprot.fasta.gz
```

Build the database:
```
#pull the config files
cp /lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.ragnarok/ragnarok/assets/template_entap* .
mv template_entap_run.params entap_run.params
mv template_entap_config.ini entap_config.ini

#build the database
mkdir entap_db

apptainer exec -B $PWD docker://plantgenomics/entap:2.3.0 \
    EnTAP \
        --config \
        --run-ini ./entap_run.params \
        --entap-ini ./entap_config.ini \
        --out-dir entap_db \
        -t 24 
```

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


