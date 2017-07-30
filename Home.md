# Intro

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; WolfeStyle is a matplotlib python style sheet designed to portray more modern plot visuals from other software like Mathematica. I'm personally not overly fond of the default stylesheet and none of the other included stylesheets really met my needs. Hence, the Wolfe stylesheet. This stylesheet is based upon the included stylesheet 'bmh', by [Cameron Davidson-Pilon](https://github.com/CamDavidsonPilon/Probabilistic-Programming-and-Bayesian-Methods-for-Hackers/). 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This stylesheet renders a 10" x 8" image. Larger than what is normally required but easy to shrink as necessary, rather than trying to increase the figure size using code.

This is a work in progress

# A dependency

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; One dependency does exist. The style requires the font 'Comfortaa', A beautiful, free font from ajohan (aajohan@gmail.com). Most Linux distributions include this font by default, but just in case I have also uploaded the font to this repo. Download it and install as per your OS' requirements. 

# Importing in Python

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pulled directly from matplotlib.org
> You can create custom styles and use them by calling style.use with the path or URL to the style sheet. Alternatively, if you add your <style-name>.mplstyle file to ~/.matplotlib/stylelib (you may need to create this directory), you can reuse your custom style sheet with a call to style.use(<style-name>). Note that a custom style sheet in ~/.matplotlib/stylelib will override a style sheet defined by matplotlib if the styles have the same name.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Note that I have not been able to make the above work if the Python libraries are running through Conda notebooks (IE: when matplotlib is called from ~/anaconda3/pkgs/). In that case, just place wolfe.mplstyle in the same folder as the other .mplstyle files or use the entire path to the file when calling stlyle.use:

`plt.style.use('~/home/[user]/[path to file]/wolfe.mplstyle')`

# Examples with Default Sizes and Options
Note: these images can be pulled from this repo to view sizes natively. 

|BMH|Default|
|:---:|:---:|
|![](https://github.com/zwolfe21/wolfestyle_python_matplotlib/blob/master/images/BMHStyle.png)|![](https://github.com/zwolfe21/wolfestyle_python_matplotlib/blob/master/images/ClassicStyle.png)

|Seaborn|Wolfe|
|:---:|:---:|
|![](https://github.com/zwolfe21/wolfestyle_python_matplotlib/blob/master/images/SeabornStyle.png)|![](https://github.com/zwolfe21/wolfestyle_python_matplotlib/blob/master/images/WolfeStyle.png)|
