Visualization: 
![Effect plot of predicted starting salary across language and image AI exposure](images/visual.png)

Writeup: 
The visual shows predicted median starting salaries from the chosen transformed
model, which uses log salary as the response, and
language exposure, image exposure, and CIP family as predictors.
AI exposure measures how much a major's typical jobs rely on abilities that 
current AI applications can perform, such as language and image tasks. 
It's standardized so that 0 is the average occupation, and 
higher scores mean more exposure.
There are two panels, one for each type of AI exposure, and each panel varies 
one exposure score while holding the other at its mean. Five of the 37 CIP
families are represented on the graph, chosen based on which ones I believe are
most relevant to Duke students since 37 lines on a graph looks very cramped. 
AI image exposure shows a positive relationship with salary, meaning that,
holding AI language exposure constant, a major with higher AI image exposure 
is expected to have higher median starting salary compared to a major with lower
AI image exposure on average. 
On the other hand, AI language exposure appears to have a 
negative relationship with median starting salary, meaning that, holding AI
image exposure constant, a major with higher AI language exposure is expected 
to have lower median starting salary compared to a major with lower AI language
exposure, on average. The large vertical gaps indicate that the difference 
CIP families determine much larger differences in pay than either exposure score
For instance, across all exposure levels, engineering has a significantly 
higher median starting salary compared to biological sciences. This perhaps
isn't the best thing to see for students, since it seems that one has to 
determine whether to chase their dreams or their salary if their dream major
does not belong to a high-paying CIP family. The lines on the graphs are also 
curved, since the model log transformed the response of median starting salary,
but the visualization converted the y axis back into linear (dollars). So what 
does this really mean? Well, from a pure money point of view, your major choice
is way more important than how exposed to AI that major is. In addition, if a 
field is always rumored to be easily replaced by AI someday, especially in the
image department (e.g. visualizations, producing plans...), it likely pays
decently well, at least when you first start off. Whether one is willing to 
take that potential risk of getting replaced by AI is up to them. 

AI Usage:
I learned the code for the final visualization primarily through Claude. 
I wanted a visualization for a linear regression model, and since we never
really done anything similar in class, I searched online and found this paper:
Fox, J. (2003). Effect Displays in R for Generalised Linear Models. 
Journal of Statistical Software, 8(15), 1–27. 
https://doi.org/10.18637/jss.v008.i15. 
I liked figure 1 of this paper, and I asked Claude for help to make that 
visualization for my model. 