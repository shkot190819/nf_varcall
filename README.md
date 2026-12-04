# nf_varcall

Учебный пайплайн на Nextflow для поиска генетических вариантов по парным FASTQ-ридам. Он обрабатывает риды с помощью fastp, выравнивает их на референс с помощью BWA-MEM, помечает дубликаты с помощью SAMtools, вызывает и нормализует варианты с помощью BCFtools и собирает сводный отчёт MultiQC.

## Что я добавила

За основу я взяла готовый учебный пайплайн на Nextflow и добавила два этапа:

- `markdups` — помечает дубликаты в BAM-файлах с помощью `samtools markdup` перед вызовом вариантов.
- `vcfnorm` — нормализует варианты относительно референса с помощью `bcftools norm`, разбивает мультиаллельные записи на отдельные и сохраняет сжатый VCF с индексом.


## Быстрый запуск

Установи Nextflow и один из инструментов, перечисленных ниже. Тестовые FASTQ-файлы и референс `MT.fna` уже есть в каталоге `data/`.

```bash
git clone https://github.com/shkot190819/nf_varcall.git
cd nf_varcall
nextflow run . -profile apptainer
```

Подставь в `-profile` имя профиля, который соответствует твоему окружению.

| Профиль | Инструмент |
| --- | --- |
| `conda` | Conda |
| `mamba` | Mamba |
| `docker` | Docker |
| `apptainer` | Apptainer |
| `singularity` | Singularity |

## Запуск на своих данных

Передай шаблон имён парных FASTQ-файлов через `--reads` и путь к референсу в формате FASTA через `--reference`.

```bash
nextflow run . -profile docker \
  --reads '/path/to/reads/*_R{1,2}.fastq.gz' \
  --reference '/path/to/reference.fasta'
```

## Результаты

- `results/varcall/` — исходные VCF и нормализованные `*.norm.vcf.gz` с индексами `.tbi`.
- `results/report/` — сводный отчёт MultiQC.
- `results/qcontrol/` — отчёты fastp.


