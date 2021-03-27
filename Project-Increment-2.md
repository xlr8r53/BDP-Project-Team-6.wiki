# CSEE5590/490: Big Data Programming

# Project Increment 2

Instructor - Zeenat Tariq

Team Number :- 6

**1.Project Title and Team Members**

**International Student Data Analysis using Twitter**
**API**

● Tanvi Jain

● Saikumar Reddy Papagari

● Amarnadha Reddy Ankireddypalli

● Thotakura Naga Mounika

**2. Introduction**

This project focuses on extraction of dataset (Twitter Data)
from the Twitter API regarding all the information related to
international students and using different tools like Hive,Hue
pySpark, Solr to show different aspects of the data in a
visualization form.

**3. Background**

Twitter sentiment analysis is done in different ways before,
using panda is the most common way. We will be using
different hashtags which are related to international students
and events related to international students to get a hold of
better results based on those hashtags and more information
about what events really took place and different aspects they
bring out. Here are some references of projects people have
done implementing twitter analysis with big data, we are going
to follow some aspects of these projects but our dataset is
new and is extracted only for this project, so we could only
find references related to those projects which have totally
different dataset and completely different objectives.

1. https://github.com/dsuarez993/bigdata-realtime-twitter-an
alysis

2. https://github.com/6vedant/TwitterAnalyticsHadoop

3. https://www.toptal.com/apache/apache-spark-streaming-t
witter


**4. Goals and Objectives:**

**● Motivation**

Studying abroad is a journey of education and discovery.
There are currently over 1 million international students from
more than 220 countries, coming to the United States
annually. The individuals from this group belong to the
international student community and we came to the United
States to get a higher education. There are numerous
situations where we are relied upon to follow those standards
which the overall US citizens are not expected to follow in the
long run since we have a place with the foreigner gathering.
So, this gave us the establishment for this task and we chose
to feature the fundamental information like percentage of
students going to the United States for education, the
probability of getting a work VISA, Immigration rules change
for F-1 Visa during COVID, Jobs for international students
during covid(H1B sponsorship).

**● Significance**

Big data tools help to analyze the huge data which helps to
provide efficient results.The sentimental analysis provides a
brief understanding of various challenges that international
students are currently facing and impact of covid-19 on the
visa assurance.

**● Objectives**

The objective of this project is to get twitter data
extraction using Twitter Data Analysis and then cleaning the
data, performing sentimental analysis and importing files into
Hadoop where we used different tools like Hive,Solr and
pySpark.

**● Features**

The main feature of the project is to collect the Real timed
tweets from the twitter API, also by performing the ETL which
means we preprocess the data and extract the necessary
data and then we load the extracted data in our HIVE.
Performed topic modelling using LDA and gensim model, and
done visualization of the top 4 topics by t-SNE visualization.
Performed word cloud visualization using pyspark.

**5. For all the features developed for this increment, write**
**a documentation describing the design, implementation,**
**testing, and deployment (including**
**the precise descriptions and**
**screenshots).**

**•Dataset**

We collected the data using twitter API using developer
account and API keys. We have used different hashtags to
get data related to 3 different scenarios as follows :-

1. Generic International Student Data (#F1visa
#intlstudents #internationalstudents #studyinUSA)

2. Immigration rules change for F1 Visa during COVID in
2020 (#AbolishICE)

3. Jobs for international students during covid (H1B
sponsorship) (#H1B, #h1bjobs)

From the extraction we have the information about the
tweet itself like this :-

The information about the user as well -

It has all the different fields, which we will filter and use
later using big data tools to perform queries and
visualization.

These are some of the features and the description of those
features :-

•Detail design of Features with Project Workflow

•Analysis (Details about data)

We have extracted dataset using twitter API, these datasets
are extracted using different hashtags focusing on different
events related to international students, dividing the events
and dataset is crucial since we want this project to be
informational and focus on different aspects through different
datasets. We will use sentiment analysis on the text (tweet)
and use different queries to extract important features and
visualize them in Tableau.


**•Implementation (Using Hadoop and Cassandra for**
**Analysis)**

**Data extraction :-**

**Preprocessing of the data**

Solr:
1. Creation/generation of instance & Collection:

2. Edit the schema.xml created with the instance generation inside the configuration folder to change
the attributes based on the dataset given:

3. Open the solr browser in the web browser and select the create collection on the left side
dropdown.

4. Set "Tweet Id" as the primary key.

5. Select the document type to csv. Then copy paste all the data inside the dataset into the
documents field and submit the document.

HIVE:


Created the database and database table in hive and
loaded the data into hive table for AbolishICE dataset:

Created the database and database table in hive and
loaded the data into hive table for F1visa dataset:

Visualized the output:

Created the database and database table in hive and
loaded the data into hive table for h1b dataset:

Visualized the output:

Created the database and database table in hive and
loaded the data into hive table for intlstudents dataset:

Visualized the output:

Created the database and database table in hive and
loaded the data into hive table for study in USA dataset:
Visualized the output:

Imported file into hdfs

Created the database and database table in hive and
loaded the data into hive table for General dataset:

**Visualized the Output:**

Loading the studentdata into the hadoop

1. First imported the .txt files into cloudera and then created
a directory with name “StudentData” and moved the
imported files into the directory

2. The output data which is loaded into Hue for
tweetsdata_Newgraduates.txt

3. Similarly, for the tweetsdata.txt

4. The output for file study.txt is as follows:
Working with Spark using Scala:

The number of Tweets from various countries (Query)
To retrieve the various languages in which tweets about
web series are created.

The number of tweets about the web series in various
languages was tallied.

**• Preliminary Results (Visualization of**
**Results)**
a.
b.
c.
d. Creating word cloud using pySpark


**•Project Management**

O **Implementation status report**

**▪ Work completed:**

**● Description :-**

We have completed the extraction of dataset from twitter
using twitter API, completed the tweets preprocessing
part, sentiment analysis of those tweets. We have also
started working on hadoop and pySpark and completed
loading of the dataset in hive and creating tables, and
creating pySpark and working on the tweets (text
processing) aspect in spark to perform different analysing
techniques. Loaded dataset into solr as well to work on
the analysing aspect.

**● Responsibility (Task, Person)**

**Amar** - Data Extraction using tweepy, Creating collection and
Instance in Solr, Editing schema.xml in accordance with
dataset, Loading the dataset (.csv file) into Solr.

**Sai** - Importing the text files into Hadoop-Hue and exploring
on working with Scala queries.

**Mounika** - Data extraction , loading table in Hive and
documentation.

**Tanvi** - Twitter data collection from twitter API, preprocessing,
(removing numbers, punctuations, words less than length 2,
stemming, removing stopwords), using Gensim, Build the
bigram and trigram models, LDA model for topic modelling,
Word Cloud of Top N words in each topic, plot Word Count
and Weights of Topic Keywords, t-SNE clustering of 4LDA
topics, using pySpark for word cloud and text
analysis/visualization.


**● Contributions (members/percentage)**

Amar - 20%
Sai - 20%
Mounika - 30%
Tanvi - 30%

**▪ Work to be completed**

**● Description**

We have to perform ETL process using spark’s batch
processing, and analysis using different pySpark codes
to analyse the text data and different aspects of it, and
also visualize them using Tableau. We have to

**● Responsibility (Task,**
**Person)**

**Tanvi** - performing more analysis and text visualization and
sentiment analysis in pySpark on the other 2 events well
(AbolishICE and h1b), visualizing the important data using
Tableau

**Mounika** - Implementing SQL and HIVE queries and using
sqoop to transfer data from SQL to HDFS

**Amar** - Performing various queries in Solr, sentiment analysis
using pySpark, visualisation using seaborn.

**Sai** - Data analysis using Scala for different datasets.

**● Issues/Concerns**

The big data tools and the tasks performed by increment 2
might alter a bit later on in the final phase of the project based
on the time and knowledge constraints and what aspects will
be important to showcase, if the project demands only
hadoop, spark and solr, or addition of another big data tool for
better data analysis, this can be only determined after moving
forward with current plan and seeing how well it goes or if
there is a need to change the plan.

**6. Once you are done with the above report, for story**
**telling part of the project, address all the questions given**
**in the following link for Increment 2 storytelling under**
**Assignment 02section:**

**1. Who**

The international students who are studying
in the United States Of America.(or overseas).

The dataset is extracted using different hashtags to get data
related to 3 different scenarios as follows :-

1. Generic International Student Data (#F1visa
#intlstudents #internationalstudents #studyinUSA)

2. Immigration rules change for F1 Visa during COVID in
2020 (#AbolishICE)

3. Jobs for international students during covid (H1B
sponsorship) (#H1B, #h1bjobs)

**2. What**

Yes,the data set records the targeted events, activities, behaviors,
etc. in Assignment 1. This is fundamentally about the variables.
It records the username, the location, the tweets which tell us about
what the users really think about the specific event that happened.

**3. When**

The events take place on how people reacted to the challenges
faced by an International students during COVID like immigration
rules for F1visa, jobs for international students during covid(H1B
sponsorship).

**4. Where means two things:**

These challenges can be faced by any international students
in a foriegn land, where they are a part of the immigrant
community and do not have access to the perks that
The citizens of that country get, which makes life a bit
harder for even the very basic requirements of living.
5. Why means the possible causes and/origin of the problem.
Due to the increase in the intake of international students over a
period of time.

**6. How:**

It happened during COVID, as a result there was a massive
Unavailability of jobs(new graduates), many have lost their jobs
due to pandemic, immigration rules change for F1 Visa during
COVID.


**References:**

1. https://docs.cloudera.com/documentation/enterprise/6/6.
3/topics/cm_mc_solr_service.html

2. https://docs.cloudera.com/runtime/7.2.7/search-managin
g/topics/search-updating-the-schema-in-a-solr-collection.
html

3. https://github.com/dsuarez993/bigdata-realtime-twitter-an
alysis

4. https://github.com/6vedant/TwitterAnalyticsHadoop

5. https://www.toptal.com/apache/apache-spark-streaming-t
witter

6. http://spark.apache.org/

7. https://www.toptal.com/spark/introduction-to-apache-spar
k

8.https://hadoop.apache.org/

9.https://www.infoworld.com/article/3236869/what-is-apache-s
park-the-big-data-platform-that-crushed-hadoop.html

10.https://towardsdatascience.com/extracting-data-from-twitte
r-using-python-5ab67bff553a