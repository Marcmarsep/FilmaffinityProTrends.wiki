# FilmaffinityProTrends
# ![image](http://www.saidaonline.com/en/newsgfx/pop-corn-movies-saidaonline.jpg)
## Filmaffinity Professional Reviews Trends

Welcome to the _FilmaffinityProTrends_ wiki!

**The Dataset**

_This Dataset in **csv** format separated by semicolons i contains a tendency of a review extracted from the Filmaffinity website in each record. The trends can be positive, neutral, or negative. In addition, it includes in each record: the title, the year of publication of the film, the distribution of actors, as well as the author of the review and the medium where it was published._

_The purpose of having extracted these data is to be able to perform a statistical analysis through which to create clusterings, in addition to analyzing whether the different variables are dependent. Trying to find out for example, if the cast, the actor or the director of the review are determining factors._

_The purpose of having extracted these data is to be able to perform a statistical analysis through which to create clusterings, in addition to analyzing whether the different variables are dependent. Trying to find out for example, if the cast, the actor or the director of the review are determining factors._

_As a future work, it would be interesting to create a relational database, in which also add factors such as the budget for creation, the income generated and even the criticism of web users. It could also be revealing to contrast with other similar websites._

**The Script**

_This work also includes the script through which the data has been obtained. The script is programmed in **python** and makes extensive use of **beautifulsoup** library._

_Basically we must control the **MAX_REGS** variable from which we control the maximum number of records that we want our data set to have. There are also some time.sleep declared to control the amount of url we request per second, in order to avoid being banned._

**Thanks.**

_All the data in this dataset are public and are obtained from the Filmaffinity website. I want to thank the filaffinity website for its great work both as a directory of movies, as a repository of reviews, as well as creating a community where movie lovers can consult and interact._
