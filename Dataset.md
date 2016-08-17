# Dataset

## Purpose

This dataset is built for purpose of model training and evaluation.

## Dataset Crawler

The leadership board pages of around 300+ companies are crawled with the help of [Jsoup](https://jsoup.org/).

The [crawler script](../blob/master/ie/src/main/scala/com/intel/ie/evaluation/preparation/crawl/CrawlMain.scala) reads in a list of company urls and returns the clean page content with people profile in a single line. For example, 

```
Tim Cook, CEO
Angela Ahrendts, Senior Vice President Retail and Online Stores
Eddy Cue, Senior Vice President Internet Software and Services
```

The crawled raw pages are stored in folder [data/evaluation/web](../tree/master/ie/data/evaluation/web), each subfolder contains one company.

## Manual Data Labelling

For the purpose of evaluating the NER performance, we need a set of ground truth.
Since there are no available labelled data, some manual work is required.
To speed up the label process, you can use [LabelHelper.scala](../blob/master/ie/src/main/scala/com/intel/ie/evaluation/preparation/label/LabelHelper.scala) to get automatic labeled result and manually review it.

Entity **Person, Title, Department** are labelled separately.

The Person is labeled as ```\t1[PersonName]\t```

The Title is labeled as ```\t2[TitleName]\t```

The Department is labeled as ```\t3[DepartmentName]\t```

For example, the above data is labeled as follows:

```
\t1Tim Cook\t, \t2CEO\t
\t1Angela Ahrendts\t, \t2Senior Vice President\t \t3Retail and Online Stores\t
\t1Eddy Cue\t, \t2Senior Vice President\t \t3Internet Software and Services\t
```

Manual labeled pages are put in the folder [data/evaluation/maunal](../tree/master/ie/data/evaluation/manual), each subfolder contains one company.

## Extract labeled relations

Having labeled the data, [TabConverter.scala](../blob/master/ie/src/main/scala/com/intel/ie/evaluation/preparation/label/TabConverter.scala) parses the labeled files and extracts a list of relations for each page, and the results are stored in [data/evaluation/extraction](../tree/master/ie/data/evaluation/extraction) 