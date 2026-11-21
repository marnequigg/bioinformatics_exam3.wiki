# Bioinformatics Exam 3: Annotation!

For this project, I am going to help Zane with genome annotation of a blue ash using SwissProt (Viridiplantae) for protein evidence and RAGNAROK for assembly. This will help us understand what best practices are for which protein evidence to use in annotation. Is a well-documented database from a model species or RNA from that species better for gene annotation?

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
#grab the files
cp /lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.ragnarok/ragnarok/assets/template_entap* .
mv template_entap_run.params entap_run.params
mv template_entap_config.ini entap_config.ini

#make the directory
mkdir -p entap_db

#build the database
apptainer exec -B $PWD docker://plantgenomics/entap:2.3.0 \
    EnTAP \
        --config \
        --run-ini ./entap_run.params \
        --entap-ini ./entap_config.ini \
        --out-dir entap_db \
        -t 100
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
#SBATCH --time=3-00:00:00
#SBATCH --error=outfiles/job.e%J
#SBATCH --output=outfiles/job.o%J

eval "$(conda shell.bash hook)"
conda activate ragnarok

# Check versions
nextflow -version
apptainer --version

# Tweak nextflow garbage collection
export NXF_OPTS="-Xms500M -Xmx2G"
export NXF_ANSI_LOG=false

# Set tempdir
SCRATCHDIR="/lustre/isaac24/scratch/$USER/ragnarok_temp"
export APPTAINER_CACHEDIR=$SCRATCHDIR
export APPTAINER_TMPDIR=$SCRATCH

# Run ragnarok
nextflow run /lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.ragnarok/ragnarok/main.nf \
    --publish_dir "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/02.ragnarok_again" \
    --genome "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/01.genome/QUAD-15_Reannotation_Marne/quad15_v-T-B.H.C.C.A.A.FINAL.hap1.fasta" \
    --cds "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/01.genome/QUAD-15_Reannotation_Marne/pe57_v-T-B.H.C.C.A.A_diploid.cds.fna" \
    --protein "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.protein_refs/uniprot_sprot.fasta" \
    --ill "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/01.genome/QUAD-15_Reannotation_Marne/RNAseq/Fquadrangulata" \
    --nlrs false \
    --perform_masking true \
    --mask_helixer consensus \
    --mask_tool hite \
    --skip_qc true \
    --skip_trim false \
    --design "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/01.genome/QUAD-15_Reannotation_Marne/mikado_consensus_conf.tsv" \
    --scoring "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.ragnarok/ragnarok/assets/plant_microexon_filter.yaml" \
    --homology "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.protein_refs/uniprot_sprot.fasta" \
    --contam "insecta,fungi,bacteria" \
    --entap_db "/lustre/isaac24/scratch/mquigg1/blue_ash_annotation/00.protein_refs/entap_db" \
    --final_prefix "quad15_marnes-version" \
    -profile local,sixteen \
    -resume
```

## Results

### Busco Comparison
| Metric | (Marne's Version) | (Zane's Version) |
|---|---|---|
| Complete BUSCOs (C) | 1990 (98.2%) | 2006 (99.01%) |
| Complete and single-copy (S) | 1376 (67.9%) | 1256 (61.99%) |
| Complete and duplicated (D) | 614 (30.3%) | 750 (37.02%) |
| Fragmented (F) | 14 (0.7%) | 16 (0.79%) |
| Missing (M) | 22 (1.1%) | 4 (0.20%) |
| Total BUSCO groups searched | 2026 | 2026 |

## Conceptual Questions
Where do your nucleotide and protein compleasm results disagree? What does a gene that is complete at the nucleotide level but missing or fragmented at the protein level tell you — about your assembly, about Helixer, or about both?
How reasonable does your Helixer annotation look? Use your gene count and structure summary, compared against the published annotation for your species, to support your answer.
How could you use the assembly and the annotation together in your own research? Be specific about the question you would ask and which output you would actually need.


