Welcome to the bioinformatics wiki!

# Preprocess
Что мы должны получить из открытых данных
_Source: Supplementary Material_

*Precalculted:* genome-wide annotation of promoters and a comprehensive collection of transcription factor binding site (TFBS) predictions in all promoters.

1. Коллекция промотеров - reduce от ренджей, сгруппированных по id (entrezgene или RefSeq)
2. Берем 500 нуклеотидов вокруг TSS
3. Считаем кол-во вхождений каждого мотива (имя мотива равно имени транскрипционного фактора)
