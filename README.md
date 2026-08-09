<h1> Handling Uncertainty: Statistics and coding </h1>


<h2>Description</h2>
A statistical analysis project examining 704 episodes of Star Trek (1966–2005) to investigate relationships between IMDB rankings, series, air date, and gender representation both on-screen (Bechdel-Wallace Test) and behind the scenes (female writers, directors, executive producers). The analysis progresses through One-Way and Two-Way ANOVA (with Tukey's HSD post-hoc testing) to compare rankings across series and by writer/director gender, simple linear regression to test for ranking trends over time (with residual diagnostics for normality and homoscedasticity), an ANCOVA testing Female Director against Air Date as a covariate, and logistic regression modelling the odds of an episode passing the Bechdel-Wallace Test based on the gender of its writer, director, and executive producer (with a follow-up model adding year as a predictor). Each result is interpreted in writing, including a discussion of statistical significance vs. effect size, potential bias in the data (recency/self-selection bias in IMDb ratings), and what the findings imply about representation in the franchise over time.
<br />


<h2>Languages and Utilities Used</h2>

- <b>Python</b> 
- <b>pandas</b>
- <b>seaborn (interaction/point plots, regression plots)</b>
- <b>matplotlib<b>
- <b>numpy<b>
- <b>scipy (statistical diagnostics)<b>
- <b>statsmodels (OLS regression, ANOVA/ANCOVA, Tukey's HSD, logistic regression)<b>



<h2>Environments Used </h2>

- <b>Windows 11</b>
- <b>Excel</b>

<h2>Results:</h2>

<p align="center">
Linear regression model: <br/>
<img src="https://i.imgur.com/XFfLl2R.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Bechdel test:  <br/>
<img src="https://i.imgur.com/moHzOjm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Homogeneity of regression slopes: <br/>
<img src="https://i.imgur.com/O6AAN7w.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Log regression results:  <br/>
<img src="https://i.imgur.com/J8N6A3J.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
