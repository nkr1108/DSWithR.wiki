### **Data Science Venn Diagram**

![image](https://github.com/user-attachments/assets/dc7d07ae-0601-4862-ae4a-280317c5e9df)

### **Housekeeping**
* I used Open Source Edition of RStudio - RStudio Desktop (Best is google :-)). We also need to install R programming language from cran.rstudio site. https://cran.rstudio.com/
* R Manual - https://cran.r-project.org/doc/manuals/r-release/R-intro.html
* Interesting point about RStudio - On the right bottom corner, it has list of all the R packages. It also has Help. 
* Setup default working directory. Tools -> Global Options -> General. Also from Console `getwd()` gives current working directory, similarly we can set working directory as `setwd('Users/xxx/xxx')`
* Getting help with R `help(topic)` or `??topic`
* Browse files in the current directory `dir()`

### **R Basics**
* Division `/` and Modulo `%%`
* `class(variable)` returns the data types
* Vector - Combine Function eg. `cvec <- c('U','S','A')`
* `cvec <- 1:10` creates sequential numeric vector 
* `matrix(cvec)` creates matrix
* `matrix(cvec, nrow = 2)` creates matrix of 2 x 5, fills the matrix by column ie 1, 2, 3 in the different column
* `matrix(1:12, byrow = FALSE, nrow = 4)` creates matrix of 4 x 3, 1, 2, 3, 4 in same column
* `x = rep(NA, 10)` sets a vector of 10 `NA` values (we often populate vectors that we intend to fill with NA, which means ‘not available,’ before actually filling them)
* `set.seed()` function allows us to replicate our work. Computers are not truly random: they employ ‘pseudo-random’ processes, and ‘setting a seed’ allows us to generate the same ‘random’ process multiple times
* `rnorm(n, mean = 0, sd = 1)` is used to generate random numbers from a normal (Gaussian) distribution



