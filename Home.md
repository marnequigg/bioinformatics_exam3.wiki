# Bioinformatics Exam 3: Annotation!

For this project, I am going to help Zane with genome annotation of a blue ash using SwissProt (Viridiplantae) for protein evidence and RAGNAROK for assembly. This will help us understand what best practices are for which protein evidence to use in annotation. Is a well-documented database from a model species or RNA from that species better for gene annotation?

**Deliverables**: wiki documentation, stats table (nucleotide vs. protein completeness), basic annotation summary (gene count, mean gene length, mean exons per gene), and reflection.

## Set Up

**Working directory**: `/lustre/isaac24/scratch/mquigg1/blue_ash_annotation`
*I will move this to UTK0032 when we free up storage.

### Input information
Species: _Fraxinus quadrangulata_

Ploidy: Diploid

Citation for the genome publication: Zane's brain/notes

Path to the data: `/lustre/isaac24/proj/UTK0032/TSIP_ash/QUAD-15_Reannotation_Marne`

### Tools used
[RAGNAROK](https://github.com/ryandkuster/ragnarok)

### Building the EnTap Database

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

## Reflection
The goal of this comparison is to determine if using more specific protein evidence increases the quality of a genome annotation. Here, I used RAGNAROK to annotate the genome of _Fraxinus quadragulata_. Previously, Zane Smith (you've probably heard of him before) used deep RNA-seq data from _F. quadrangulata_ as protein evidence, whereas I used the SwissProt protein database. The SwissProt database is mostly comprised of _Arabidopsis_. Since both used the same genome annotation, I can directly compare how more-specific protein evidence can impact the annotation.

First, the number of complete BUSCOs varies slightly. MV has 0.9% less complete BUSCOs, for a total of 16 compared to ZV which has 14. I am quite shocked at how small the difference is here, I hypothesized that the less-specific protein evidence would have many fewer complete BUSCOs. The largest deviation between the levels of protein evidence is apparent in the complete and single copy as well as the complete and duplicated categories. MV has ~6% more complete and single copy genes, but ZV has ~7% more complete and duplicated genes. This may be due to the Helixer’s ability to identify paralogs. More protein evidence may have been able to prevent the collapsing of some paralogs during annotation. Fragmentation is very similar (<1% difference) across both versions. Another notable comparison is MV has 1.1% missing, and ZV has 0.20% missing. While these are both fairly low numbers compared to most plant genome assemblies, the discrepancy here further highlights the utility of more-specific protein evidence.

Overall, ZV created a better annotation, but MV was a very close second. The difference between MV and ZV is akin to the difference between _evermore_ and _folklore_, they’re basically the same thing but _folklore_ is slightly better (just because it has _the last great american dynasty_).