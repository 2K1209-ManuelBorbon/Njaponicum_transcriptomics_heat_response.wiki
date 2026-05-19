The evaluation of the assemblies is done using the softwares BUSCO and QUAST.

## BUSCO
### Input data
* Draft assembly in FASTA format
* Organism database

### Example code:
`busco \
  -i $FLYE_ASSEMBLY \
  -l embryophyta_odb10 \
  -o flye_busco_chr3\
  -m genome \
  -c 2`


## Key parameters
| Parameter| Purpose|
| --- | --- |
| `-m` | Determines the assessment mode|

BUSCO provides a quantitative measure of the completeness of the assembly, this is done via comparing the conserve genes for this species in a database to the ones found in the assembly. In our case, this metric is not insightful. I was analyzing only chromosome 3 out of the whole karyotype of _Niphotrichum japonicum_, which will yield a small BUSCO score.


## QUAST
### Input data
* Draft assembly in FASTA format

### Example code:
`quast.py \
  -o $WORKDIR \
  -t 2 \
  -l CANU,PILON \
  $CANU_GENOME \
  $PILON_OUT`

