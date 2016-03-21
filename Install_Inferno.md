## Installing Inferno

Install the latest version of R (as of 03/21/2016 it is version 3.2.4 (Very Secure Dishes)). Then start R and type the following commands (cut/paste) at the R prompt: 

\> `options(install.packages.check.source = "no")`<br>
> `install.packages(c("rscproxy","rcom"),repos="http://rcom.univie.ac.at/download",lib=.Library,type="win.binary")`<br>
> `library(rcom)`<br>
> `comRegisterRegistry()`<br>
> `installstatconnDCOM()`

This will install statconnDCOM and set the R environment for Inferno.

Then download the Inferno executable and install it.