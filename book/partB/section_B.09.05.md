# Prediction using regression

So far, we have learned how to estimate a regression line that best fits the relationship between two variables and how to interpret the slope coefficient. But regression can also be used for a practical purpose: making predictions. If we know the value of the independent variable for a particular observation, we can use our estimated regression equation to predict what the value of the dependent variable should be.

Prediction is central to many policy applications. A ministry of education might want to predict school enrollment based on demographic trends. A public health agency might want to predict disease incidence based on vaccination coverage. An economic planning unit might want to predict unemployment based on GDP growth. In each case, regression provides a systematic way to make these predictions based on observed patterns in the data.

## 5.1 The prediction equation

Once we have estimated a regression model, we have two numbers: the intercept ($b_0$) and the slope ($b_1$). These two numbers define the regression line, and we can use them to predict $Y$ for any value of $X$.

The **prediction equation** is simply the estimated regression equation with a specific $X$ value substituted in:

$$\hat{y} = b_0 + b_1x$$

where $\hat{y}$ (read as "y-hat") is the predicted value of $Y$ for a given value of $X$.

Let's return to our Nepal child marriage example. Recall that we estimated the relationship between age at first marriage and years of education for women in Nepal using MICS data. Our estimated regression equation was:

$$\hat{E}(\text{edu} \mid \text{marriage\_age}) = 3.82 + 0.25 \times \text{marriage\_age}$$

This equation tells us how to predict a woman's education level based on her age at marriage. The "E" with a hat ($\hat{E}$) reminds us that we are predicting the expected or average education level for women who married at a particular age, not the exact education level for any specific woman.

Let's make some predictions. Suppose we want to predict the education level for women who married at age 20:

$\hat{y} = 3.82 + 0.25(20) = 3.82 + 5.00 = 8.82$ years

Our model predicts that women who married at age 20 have, on average, 8.82 years of education.

What about women who married at age 21?

$\hat{y} = 3.82 + 0.25(21) = 3.82 + 5.25 = 9.07$ years

For women who married at age 21, the predicted education level is 9.07 years.

Notice something important: the difference between these two predictions is exactly 0.25 years $(9.07 - 8.82 = 0.25)$. This is not a coincidence. It is exactly the slope coefficient. The slope tells us how much the predicted value changes when $X$ increases by one unit. Every time we increase marriage age by one year, the predicted education level increases by 0.25 years. This is true whether we compare age 20 to age 21, age 15 to age 16, or any other one-year difference.

This insight reveals an important connection: **the slope coefficient is the difference in predicted values for observations that differ by one unit on $X$**. This is why we interpret the slope as "the change in $Y$ associated with a one-unit change in $X$" -- it literally is the change in predicted $Y$ when $X$ changes by one unit.

:::{admonition} Practice: Making predictions
:class: tip

Using the estimated equation $\hat{E}(\text{edu} \mid \text{marriage\_age}) = 3.82 + 0.25 \times \text{marriage\_age}$:

1. Predict the education level for a woman who married at age 18
2. Predict the education level for a woman who married at age 25
3. Calculate the difference between these two predictions
4. Explain why this difference equals 7 times the slope coefficient

:::

We can make predictions for any value of $X$ within the range of our data. Table 1 shows predictions for several different ages at marriage:

[PLACEHOLDER: Table showing marriage age ($X$) from 15 to 30 in intervals of 5 years, with corresponding predicted education levels ($\hat{y}$). The table should have three columns: Marriage age (years), Calculation (showing $b_0 + b_1x$), and Predicted education (years). Example rows: Age 15: 3.82 + 0.25(15) = 7.57 years; Age 20: 3.82 + 0.25(20) = 8.82 years; Age 25: 3.82 + 0.25(25) = 10.07 years; Age 30: 3.82 + 0.25(30) = 11.32 years. Use clear formatting and align decimal points.]

Looking at this table, we can see the linear relationship clearly. Each five-year increase in marriage age corresponds to a 1.25-year increase in predicted education $(5 \times 0.25 = 1.25)$. The predictions trace out a straight line.

## 5.2 Prediction in STATA

STATA makes it easy to generate predicted values for all observations in your dataset. After running a regression, you can use the `predict` command to create a new variable containing the predicted $Y$ values.

Here is how to generate and examine predictions using our Nepal example:

```stata
* First, run the regression
regress edu marriage_age, robust

* Generate predicted values
predict edu_predicted

* Look at actual and predicted values for first 10 observations
list marriage_age edu edu_predicted in 1/10
```

After running these commands, STATA creates a new variable called `edu_predicted` that contains the predicted education level for each woman in the dataset based on her age at marriage. The `list` command lets us compare the actual education level (`edu`) with the predicted value (`edu_predicted`) for the first ten observations.

You might notice that for most observations, the actual and predicted values are not exactly the same. This is expected -- remember that our regression line shows the average or expected relationship, but individual observations will fall above or below the line. The difference between the actual and predicted value is the residual $(\hat{\varepsilon}_i = y_i - \hat{y}_i)$, which we discussed earlier when explaining the least squares principle.

You can also use the `predict` command to make predictions for specific values of $X$ that might not exist in your dataset. For example, if you wanted to know the predicted education level for a woman who married at exactly age 22.5, you could create a new observation with that $X$ value and use `predict`.

### Visualizing predictions

One of the most helpful ways to understand predictions is to visualize them. When we add the regression line to a scatter plot, the line shows the predicted $Y$ value for every possible $X$ value. Every point on the line is a prediction.

[PLACEHOLDER: Scatter plot showing the relationship between marriage age (X-axis, ranging from approximately 10 to 35 years) and education attainment (Y-axis, ranging from 0 to approximately 15 years) for the Nepal MICS data. Plot should include: (1) Individual data points as semi-transparent gray circles to show the cloud of observations; (2) The fitted regression line in a distinct color (e.g., blue or red) running through the data cloud; (3) Clear axis labels: "Age at first marriage (years)" for X-axis and "Education attainment (highest class attended)" for Y-axis; (4) Three or four specific predictions highlighted with vertical dashed lines from the X-axis to the regression line, then horizontal dashed lines to the Y-axis, showing how to read predicted values for specific ages (e.g., ages 18, 22, and 28); (5) Annotations showing the actual predicted values at these highlighted points; (6) A note or caption explaining that each point on the line represents the predicted average education level for women who married at that age. The visual should make clear that the regression line is a tool for reading off predictions at any $X$ value.]

This visualization makes several important points clear. First, the regression line runs through the middle of the data cloud -- above some points and below others. Second, for any value of marriage age on the X-axis, we can trace up to the regression line and then across to the Y-axis to read off the predicted education level. Third, the line is straight, which reflects our assumption that the relationship is linear. Finally, the scatter of points around the line shows that predictions are not perfect -- there is variation that the model does not explain.

The regression line essentially summarizes the relationship between $X$ and $Y$ in a simple, visual way. It provides a prediction for every possible value of $X$ within our data range.

:::{admonition} Practice: Interpreting predictions
:class: tip

Look at the scatter plot with the fitted regression line.

1. Find the predicted education level for a woman who married at age 24 by reading from the graph
2. Identify two observations where the actual education level is far above the predicted value (large positive residuals)
3. Identify two observations where the actual education level is far below the predicted value (large negative residuals)
4. What might explain why some women have much higher or lower education than predicted by their marriage age alone?

:::

You can create this type of visualization in STATA using the `scatter` and `lfit` commands combined:

```stata
* Scatter plot with fitted regression line
scatter edu marriage_age || lfit edu marriage_age, ///
    legend(label(1 "Observed values") label(2 "Predicted values"))
```

This command creates a scatter plot of the data points and overlays the linear fit (the regression line). The `legend` option provides clear labels for the two elements of the graph.

## 5.3 Caution: extrapolation

Prediction is a powerful tool, but it comes with an important warning: **be careful about extrapolation**. Extrapolation means making predictions for $X$ values that fall outside the range of $X$ values in your data.

In our Nepal example, suppose the youngest age at marriage in our data is 11 years and the oldest is 32 years. It would be risky to use our regression equation to predict education for a woman who married at age 5 or age 50. Why? Because we have no observations at those ages, and we do not know whether the relationship continues to hold outside the range of our data.

The relationship between marriage age and education that we observe for ages 11 to 32 might not extend in the same linear fashion to very young or very old ages. For example, at very young ages (below 10), marriage might be so rare and the circumstances so unusual that the relationship could be different. At very old ages (above 35), the women might belong to a different generation with different educational opportunities, so the relationship we estimated for younger marriage ages might not apply.

Extrapolation assumes that the relationship estimated from your data continues unchanged outside the range of your observations. This is often an unreasonable assumption {cite:p}`smith2015essential`. The safest approach is to restrict your predictions to the range of $X$ values that you actually observed in your data.

When presenting regression results in policy contexts, you should always report the range of your data and avoid making claims about predictions outside that range. If you must extrapolate (for example, to forecast future values in a time series), you should acknowledge this explicitly and express appropriate caution about the reliability of such predictions.

:::{admonition} Think about it: When might extrapolation be necessary?
:class: note

In policy analysis, we sometimes need to make predictions for values outside our data range. For example, a government considering a new minimum wage might want to predict employment effects at a wage level never previously observed.

When is extrapolation necessary for policy decisions? What can researchers do to make extrapolation more credible when it cannot be avoided?

:::

We will return to the broader question of when regression predictions are reliable when we discuss model assumptions in section 7. For now, the key lesson is simple: use regression to make predictions within the range of your observed data, and be cautious about predictions beyond that range.

