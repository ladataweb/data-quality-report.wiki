Welcome to the data-quality-report wiki!
Let's start with the download. Once you download the Tool you can just run the .exe file or unzip it manually and follow the instructions of the <a href="https://github.com/ladataweb/data-quality-report/tree/main/Manual%20Installation">manual guide</a>.

Once you made that you will find the ICON in the external tools menú inside Power Bi Desktop.
![ExternalToolMenu](https://64.media.tumblr.com/d8b0f60ecd5cc3b8741f82160b4b83a1/46523c88bcd4a182-fe/s1280x1920/1698f92ca44cfb811dbefffd12f779784490d532.png)

In order to start using the tool you can just one a new blank Power Bi Desktop, get data from the sources you are adding as tables to analyze them. Of course if you already have a dataset you want to analyze go ahead, but it might be more interesting to analyze it in early stages of projects. With your tables loaded you can go to External Tools tab and just click on Data Quality Report icon.

This will run a batch process to start a new Power Bi Desktip file from a template with all the analysis we want. It might take a some minutes depending on the size of your tables (rows and columns). Consider that analyze a distribution for each text (getting count of values) or numeric column (getting percentiles) it's an intense process. You should be worried about the size of our Data Quality Report because it will only analyze the data loading only the result and not the data itself.

## Authentication

The authentication to continue our process is the one that says "Windows Credentials" and current logged in account. Power Bi needs an authentication that's why it's asking for it. Because we have a local environment with an instance of analysis services runing at the back it should be enough.

![Authentication](https://64.media.tumblr.com/7c0b759c4520ae124a0309803a6a2c76/46523c88bcd4a182-02/s1280x1920/eafeada9f44155096d5a4c06f0bc1d5df4ecb172.png)

Once we open it shows a welcome page and other pages with analysis. The welcome page has a smal instruction guide in case we have problems with privacy levels. We can ignore them like the instruction suggests. Let's take a look at the pages.

## Tables Overview
![TablesOverview](https://64.media.tumblr.com/c865ae08ff446dbccd9cf50d418b99c2/46523c88bcd4a182-91/s1280x1920/dda9bce3419df2d3356cdbe7ec760381a63817b1.png)
In the first look we can see a summary of the tables in three sections. On the left side we have the distribution of datatypes in a table in a 100% Stacked Bar Chart that can be changed to a table with exact amounts. In the middle we have amount of rows per table. On the right we have a quick look on the percentage of valid and messy data. We can also drilldown the bar chart to get a deeper look on the errores or whites of specific columns

## Columns Distributions
The distribution analysis is separated in two, text and numeric columns. Both of them can start filtering the table in the top right slicer. The text ones or date ones will show the available values, a top 5 most repeated categories of data in the column and a detailed information about the columns.

![CategorialDistribution](https://64.media.tumblr.com/d7fe2c3d12b94aaff19258e0a03ff857/46523c88bcd4a182-31/s1280x1920/87c5bd14b04256e41d27da6315848f5c7cfc701e.png)
As the visuals suggest we can take a deep dive on a column if we just click on one of them in the table.

On the next page, for the numeric analysis, we can just change page with the button on the top (ctrl+click) or at the bottom with PowerBiDesktop. Here we have a similar page as before with small changes. Instead of top 5 categories we will see a distribution of the numeric values in regular ranges as an histogram. It is difficult to see the normal distribution if your data is highly concentred in close values, but don't be afraid because the table will help. The table has a different perspective because it is showing percentiles of the columns that will help us understand a messy distribution on the graph and a better understanding if we have outliers.

![NumericDistribution](https://64.media.tumblr.com/d59f8992a996390a40edad595c95f0ed/46523c88bcd4a182-2c/s1280x1920/741c63798f79e25314aabb215e1873ad5254b3c2.png)

## Schema
Here we can find everything related with the schema of the table to get a different understanding like datatypes or size of columns. With a single click on a column we will see again the distribution of the previous tables with the difference that text ones will show all its values and not just top 5. We can also see the valid vs errors proportion and cards with counts.

![TablesSchema](https://64.media.tumblr.com/075f059c359acad815336ff8f2a7b7cb/46523c88bcd4a182-50/s1280x1920/a4d4fc8b00d43fdd2dbec6004219ea6f0d33dee3.png)

## Word Cloud
Because it's a nice friendly visual to impact the most repeated category in our column we didn't want to miss this visual. We can navigate through tables and columns to the most repeated text. In order to see a word it must appear at least 10 times in the data to improve performance. Now we can easy check the most frequent word.

![wordcloud](https://64.media.tumblr.com/61ee670e1dc2551b4d7debd4eb3d2079/46523c88bcd4a182-9f/s1280x1920/f430b7b5a740c60b4e96b923761130935a7c2e91.png)

## Relationships
For people loading cleaner datasets and not just individual tables, we have added this page. It contains a table to get a better understanding of relationships. You will find warnings on errors for FKs, bidirectional or many to many.

![Relationships](https://64.media.tumblr.com/0df9a782276c9558a541bc551bf9a1cb/46523c88bcd4a182-58/s1280x1920/d1d7d221a2c03b444c135d8075b73db4204efe1b.png)

That's the end of the road for now. We hope you enjoy the Data Quality Report that let us improve our knowledge of our data regarding distributions, issues, etc. We hope it become handy for you.