---
title: "Parameterized Quarto Reports with Detroit Crime Data"
excerpt: "A tutorial on how to create parameterized reports with Quarto"
date: "2026-12-15"
author: "Nicholas Vietto"
draft: false
layout: single
links:
- icon: github
  icon_pack: fab
  name: Follow along with this code
  url:  https://github.com/nvietto/blog_param_reports_R
---


## Introduction

In PhD programs, professors and students have to cover a lot of ground quickly, especially in applied statistics. Students have to pick a software, learn to code (usually with no programming experience), and then learn the math behind applied statistics. All at the same time. And in all that chaos, coding becomes something to survive rather than enjoy.

But you can do a lot more with code rather than just running regression models. One of those things is Quarto.

[Quarto](https://quarto.org/) is a free, open-source publishing system built on Pandoc. You write text and code in Markdown, and Quarto turns it into a finished document, like an HTML page or a PDF (using Typst or LaTeX). One of its coolest features is parameterized reports.

I learned about parameterized reports through [Workshops for Ukraine](https://sites.google.com/view/dariia-mykhailyshyna/main/r-workshops-for-ukraine?pli=1&authuser=0), which is a series of R and Python workshops organized by Dariia Mykhailyshyna. It's a rich resource and all the proceeds go to support Ukraine. The workshops are amazing and they made me so much better at R.

So let's do a walk through on how to create a simple parameterized Quarto report with some Detroit crime data using Matt Ashby's [{crimedata}](https://github.com/mpjashby/crimedata) package. 

## Parameterized Reports

**So, what are parameterized reports, and why should you care?**

Parameterized reports let you change one input, like switching from 2019 to 2020 in some crime dataset, and get a new version of the report without rewriting it.

**What are the benefits?**

- It saves time  
- It reduces the chance of human error  
- It follows the DRY (Don't Repeat Yourself) principle  
- It makes data exploration and reproducible reporting easier

## Let's See a Parameterized Report in Action

In this post I use Detroit crime data from Matt Ashby's [{crimedata}](https://github.com/mpjashby/crimedata) package to make **one report per offense group** 

Watch this short video (1:24) to see it in action:

<iframe src="https://www.youtube.com/embed/LDbEHa1j1Dk" title="Parameterized report demo" style="width:100%; aspect-ratio:16/9; border:0;" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## How to create a Parameterized Report in Quarto

**Remember to follow along with the code in [this repository](https://github.com/nvietto/blog_param_reports_R)**

### Step 1: Generate Some Data 

This script is called **pull_data.R**, all you need to do is hit "Source" on the upper right of RStudio, see image below.

<a href="image_2.png"><img src="image_2.png" alt="The Source button in the upper right of the RStudio editor" style="display:block; margin:auto; width:70%;"></a>

***Note:** The script uses [{pacman}](https://github.com/trinker/pacman) to install and load packages. If you don't have it yet, run **install.packages("pacman")** in your console first.*

I used the "type = "sample"" parameter to keep the file small as possible. But it still may take a minute or two to run. For me it took about 2 minutes. When it's done, you should see a `data.csv` file in your **Files** pane.

<a href="image_3.png"><img src="image_3.png" alt="data.csv shown in the RStudio Files pane" style="display:block; margin:auto; width:70%;"></a>



### Step 2: Explore and Build the individual_report.qmd file

First things first, let's look at the YAML.  

#### What is a YAML?


YAML (or Yet Another Markup Language) is the block at the very top of a Quarto file. These are essentially the settings for your report like the title, author, output format and parameters.

The YAML is stubborn. So the spacing, indentation, and spelling have to be perfect. 

Although, don't panic when you see red text in your R console while rendering reports. That's just Quarto's progress log. You'll eventually see (like I mention in the video) a progress bar that progresses from 0 to 100%. 

Below are the YAML parameters for the report we are using.

```yaml
format:                    # where we chose the output type, html or pdf
  html:
    embed-resources: true  # keeps it a standalone file, easy to share
    toc: true              # adds a table of contents on the top right, not required but a really cool interactive feature
    theme: cosmo          # changes the look (fonts, colors) 
execute:
  echo: false              # hides the R code so readers only see the results
params:
  offense_group: "assault offenses"  # change this to make a report for a different offense group
```



**Note:** Quarto has a lot of built-in themes. You can browse them all [here](https://quarto.org/docs/output-formats/html-themes.html).

#### What happens if you mess up a YAML? 


Let's find out! Here I left out the colon after **author** on line 3:

<a href="image_4.png"><img src="image_4.png" style="display:block; margin:auto; width:70%;"></a>

<br>

Quarto stops and throws a `YAMLError`:

<a href="image_5.png"><img src="image_5.png" style="display:block; margin:auto; width:70%;"></a>

<br>


<figure style="text-align:center;">
  <img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExdTVxeDRnZHk1eXBqamoyaXEwbnNidnJzYTUybXM4eDVpM3l6ZmtwcyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/gJH0l1ItLtaFdHNt3S/giphy.gif" alt="" style="width:50%; height:auto;">
  <figcaption><a href="https://giphy.com/s">Source: Giphy</a></figcaption>
</figure>

<br>

**Don't panic!** The error tells you where to look. The error points to line 4, our error was at line 3. I don't know why it does that but it's pretty common in my experience. So just use the error as a guideline for where to look in your script. Kinda like the 'Find My' on apple products. 


#### Let's Take a Closer Look at Our Quarto File

If you've used Jupyter Notebooks in Python, a Quarto file is pretty much the same thing. You write text in Markdown and add code using chunks.

If you've never used Jupyter Notebooks, that's okay! Think of a Quarto file as an R script but instead of having to comment out everything with #, you can just type in it like a Word file. There's also the code chunks or blocks. There's a good tutorial [here](https://quarto.org/docs/get-started/computations/rstudio.html) on how to use code chunks in Quarto doc.

One major advantage over traditional R scripts, is that you can show your work. For example, explaining how you justified your statistical assumptions in a regression model or perhaps justifying or explaining your code.


For example, here's a snapshot of the analyses from one of my papers (full analysis doc [here](https://github.com/nvietto/Replication_Materials/tree/main/Differences%20in%20Associations%20Between%20Autonomic%20Nervous%20System%20Activity%20and%20Psychopathic%20Traits%20Across%20Stress%20Paradigm%20and%20Measures)):

<div style="display:flex; flex-wrap:wrap; gap:1rem; justify-content:center;">
  <a href="image_7.png" style="flex:1 1 300px;"><img src="image_7.png" style="width:100%; height:auto;"></a>
  <a href="image_6.png" style="flex:1 1 300px;"><img src="image_6.png" style="width:100%; height:auto;"></a>
</div>

Also, the output is completely interactive. For example, you can navigate using the table of contents or scroll right to left in your code chunks.

Overall, this document makes other people's lives easier. Whether you are a graduate student explaining your assignment to your professor or publishing in a high impact journal that (hopefully) requires open code and data. At the end of the day, it make replication easier, which is the whole point of science. 


#### Now That We Know a Wee Bit of Quarto, Let's Dive Into the Report

The first chunk is the setup chunk. It loads the packages and data, then uses the parameter to filter the data. 

```r

library(tidyverse)

# load cleaned data 

data <- read.csv("data.csv")

# where we build params for the file

counts <- data |>  # keeps only the offense group from your YAML
  filter(offense_group == params$offense_group)

year_highest <- counts |>
  slice_max(n)
```

Let's focus on the objects here: **counts** and **year_highest**. 

- **counts** takes our data then filters it down to the offense group set in the YAML.

- **counts** keeps the rows for the offense group in your YAML. So if the YAML says "**assault offenses**", it keeps the assault rows, in this situation, there will be four, one per year. If we subbed out "**assault offenses**" and added "**larceny/theft offenses**"`, it keeps the larceny/theft rows instead.

- **year_highest** takes the year with the highest count, which we will use next. 


Next, scroll down a smidge and you'll see:


<a href="image_8.png"><img src="image_8.png" style="display:block; margin:auto; width:70%;"></a>

Which creates:

<a href="image_9.png"><img src="image_9.png" style="display:block; margin:auto; width:70%;"></a>


**How does it do that?**

Each  `` `r ...` ``  is inline R code. So when you hit "render", the inline text runs just like a model would run in a R Script. So, all we're really doing is wrapping plain base R code. Learn more about inline code [here](https://quarto.org/docs/computations/inline-code.html).

Just like in the image:

```markdown
"The year with the highest police-recorded **`r year_highest$offense_group`** was **`r year_highest$year`** with a count of **`r year_highest$n`**."
```

The final chunk is our ggplot. I wont dive into the details for building plots with ggplot2. If you want to learn how, the best resource is Nicola Rennie's [The Art of Data Visualization with ggplot2](https://nrennie.rbind.io/art-of-viz/).

```r

counts |> 
  ggplot(aes(x = year, y = n)) +
  geom_line(linewidth = 1) +
  geom_point(size = 1) +
  ylim(0, 400) +
  theme_minimal() +
    theme(
        axis.title.x = element_blank(),
        legend.position = "none",
        panel.background = element_rect(color = "black"),
        axis.ticks.x = element_blank()) +
   labs(y = "Count",
       caption = "Source: {crimedata} ",
       title = "Crime Counts (Detroit)",
       subtitle = str_wrap(paste( "The Number of",
                                   params$offense_group,
                                  "recorded from 2019 - 2022"
         
       )))
       
```

Quarto will automatically run the above plot and change the data in the x and y variable based on the **params$offense_group**. Additionally, you can add **params$offense_group** into the subtitle, which will automatically change that when the report is generated.

### Step 3: Render a Report for Every Offense Group with multiple_reports.R

Now for the fun part. This script, **multiple_reports.R** renders the template once for each offense group:

```r
library(tidyverse)
library(quarto)

offenses <- read.csv("data.csv") |>
  distinct(offense_group) |>
  pull(offense_group)

for (i in offenses) {
  quarto_render(
    input = "individual_report.qmd",
    execute_params = list(offense_group = i),
    output_file = str_glue("report_{str_replace_all(i, '[^a-z]+', '_')}.html")
  )
}
```

Here's what's happening:

- **offenses** pulls the four offense group names out of our data.

- The **for loop** goes through one at a time. And **i** can be anything, its just place holder. If you want to learn more about loops and functions, Jacob Kaplan's [Crime by the Numbers: A Criminologist’s Guide to R](https://crimebythenumbers.com/functions.html) is a good free resource.

- **execute_params** replaces the offense group in the YAML with `i`, so each render gets a different group.  

- **output_file** names each report after its offense group. I know the code looks scary, but it's more bark than bite. **'[^a-z]+'** is regular expression (regex). It means "^ (caret means "not"") the lowercase letters a-z". So when **string replace all** goes into motion a string like "larceny" will be preserved but things like spaces and / will be taken out and a _ will be subbed in. So, for example, "larceny/theft offenses" becomes "larceny_theft_offenses". And you don't have to master regex to use this. It's just easier if you have variables with completely different characters in the names. For example, the expression "Larceny" or "Assault" aren't similar ordered the same character wise.

- ***Note**: You don't have to use regex to name the reports. David Keyes shows another way [here](https://rfortherestofus.com/2024/06/parameterized-reporting-quarto)*

Click **Source**, and you'll get four HTML reports, one per offense group, all from a single template.


### Finished! 


You did it! 🎉 Or I hope you were able to! I know it's tough at first but once you learn it there's no going back!

<figure style="text-align:center;">
  <img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExYW1hMGs4YmRwNGZ0a2hvYmo5MjVlMWN5NG96NWRubmN0bTYyaWh6NCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/5He16eTgpabyeEQ9t6/giphy.gif" alt="" style="width:50%; height:auto;">
  <figcaption><a href="https://giphy.com/s">Source: Giphy</a></figcaption>
</figure>



### References 

Ashby, Matthew P. J. 2019. "Studying Crime and Place with the Crime Open Database." *Research Data Journal for the Humanities and Social Sciences*. https://brill.com/view/journals/rdj/4/1/article-p65_65.xml.

Ashby, Matthew. 2023. "crimedata: Access Crime Data from the Open Crime Database." R package version 0.3.5. November 9. https://pkgs.lesscrime.info/crimedata/index.html.

Kaplan, Jacob. 2022. *Crime by the Numbers: A Criminologist's Guide to R*. https://crimebythenumbers.com/.

Keyes, David. 2024. "A Step-by-Step Guide to Parameterized Reporting in R Using Quarto." June 27. https://rfortherestofus.com/2024/06/parameterized-reporting-quarto.

Quarto. n.d. "HTML Theming." Accessed December 16, 2026. https://quarto.org/docs/output-formats/html-themes.html.

Rennie, Nicola. 2024. "Parameterized Plots and Reports with R and Quarto." October 28. https://nrennie.rbind.io/blog/parameterized-plots-reports-r-quarto/.

Rennie, Nicola. 2026. *The Art of Data Visualization with ggplot2: The TidyTuesday Cookbook*. Chapman & Hall/CRC. https://nrennie.rbind.io/art-of-viz/.

Ryan, Jadey. 2024. "Parameterized Reporting with Quarto." Presented at R-Ladies Abuja, February 21. https://jadeyryan.quarto.pub/rladies-abuja-quarto-params/slides/#/title-slide.

Seppo, Indrek. 2023. "Automatizing RMarkdown and Quarto, Parametrized Reports." RPubs, June 1. https://rpubs.com/seppo/autoquarto.

Xie, Yihui, J. J. Allaire, and Garrett Grolemund. 2026. "Parameterized Reports." Chap. 15 in R Markdown: The Definitive Guide. Chapman & Hall/CRC. Updated February 3. https://pkg.yihui.org/rmarkdown-book/parameterized-reports.





### License

Text and figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 

### How to Cite This Post

Vietto, Nicholas. 2026. "Parameterized Quarto Reports with Detroit Crime Data." December 15. https://nvietto.rbind.io/blog/param/

```bibtex
@misc{vietto2026param,
  author = {Vietto, Nicholas},
  title  = {Parameterized Quarto Reports with Detroit Crime Data},
  year   = {2026},
  month  = {dec},
  url    = {https://nvietto.rbind.io/blog/param/} 
}
```

