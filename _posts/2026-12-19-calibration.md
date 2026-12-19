---
layout: distill
title: On the Dangers of Trusting Calibration in Machine Learning
date: 2026-12-19 10:00:00
description: Any model can output probabilities. Whether they match reality is another story, and it counts whenever decisions take them at face value. Checking calibration looks easy, but the metrics are full of subtleties that can fool you. This post is about what they actually measure, and where they mislead.
tags: uncertainty calibration statistics
categories: machine-learning
og_image: https://chrhenning.com/assets/img/posts/calibration/fixed_range.png
giscus_comments: true
related_posts: true
related_publications: false
citation: false
bibliography: 2026-12-19-calibration.bib
thumbnail: assets/img/posts/calibration/fixed_range_thumb.png

authors:
  - name: Christian Henning
    affiliations:
      name: Personal Blog

toc:
  - name: When Do We Capture Aleatoric Uncertainty?
  - name: Checking Predictions Against Reality
  - name: Grouping by the Prediction
  - name: Calibration as a Ladder of Groupings
  - name: Measuring How Close We Are to the Truth
  - name: Calibrated, but Further from the Truth
  - name: What a Calibration Check Cannot See
  - name: Recalibration Is No Substitute for a Better Model
  - name: Why Check Calibration at All?
  - name: The Optimizer's Curse
  - name: The Portfolio Trap
  - name: Calibrated Doesn't Mean Useful
---

Calibration asks whether a model's uncertainty matches what actually happens. Yet passing a calibration check does not mean the uncertainty is right for any particular input, or that it is useful for downstream decision making. In this post, I explain what calibration can and cannot tell us, and how it relates to proper scores. I then turn to decision making, where predictions are put to use. Two common examples with potentially severe real-world impact, namely the [optimizer's curse](#the-optimizer-s-curse) and the [portfolio trap](#the-portfolio-trap), show how a carefully calibrated model can still lead to bad decisions.

This post ended up longer than I expected, but I believe every part is needed to see the big picture. Feel free to skip sections whose content you already know. If you are new to the topic of uncertainty in machine learning, I recommend reading my [introduction](/blog/2026/introduction-to-uncertainty/) first.<d-footnote>This post is based on part 3 of my uncertainty seminar at the UM6P College of Computing. The <a href="/assets/pdf/uncertainty_talk_um6p_2026.pdf">slides</a> are online.</d-footnote>

## When Do We Capture Aleatoric Uncertainty?

Ideally, a model's uncertainty reflects the randomness in the outcome itself, the aleatoric uncertainty. But a model is also uncertain about what it has not learned yet, which is epistemic uncertainty. In an [earlier post](/blog/2026/uncertainty-decomposition/), I looked at a popular way to decompose a model's uncertainty, and at whether it really separates the two. This decomposition applies to Bayesian models, which do not commit to a single hypothesis $\theta$.<d-footnote>It also applies to any other weighted average of hypotheses, such as ensembles, where each member is one hypothesis and all members get equal weight.</d-footnote> Instead, they average the predictions of many hypotheses, each weighted by how plausible it is given the data $\mathcal{D}$. The uncertainty of this averaged prediction, measured by its entropy, then splits into two terms:

$$
\underbrace{\mathrm{H}\big[ p(y \mid x, \mathcal{D}) \big]}_{\text{entropy of the prediction}} = \underbrace{\mathbb{E}_{p(\theta \mid \mathcal{D})} \Big[ \mathrm{H}\big[ p(y \mid x, \theta) \big] \Big]}_{\text{expected entropy}} + \underbrace{\mathrm{I}(y; \theta \mid x, \mathcal{D})}_{\text{mutual information}}.
$$

The expected entropy is the noise that the hypotheses assume, on average. The mutual information measures how much they disagree. The first is often read as aleatoric uncertainty and the second as epistemic uncertainty. The figure below shows when the first reading holds.

<div class="row mt-3 justify-content-center">
    <div class="col-md-8 col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/posts/calibration/entropy_decomposition.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The expected entropy matches the truth only where the data pin down the noise.</b> Top: hypotheses drawn from the posterior of a Bayesian model that learns both the mean and the noise (blue, with their noise bands), the data (dots), and the truth (orange). Bottom: the two terms of the decomposition along $x$, and the true aleatoric entropy. The dotted lines show both terms under the prior, before seeing any data.
</div>

In the dense cluster of data, the hypotheses agree, the mutual information is close to zero, and the expected entropy follows the true aleatoric entropy. Around the five points on the right, the hypotheses agree on the mean but not yet on the noise, and the expected entropy is off. Far from the data, both terms return to what the prior assumes. So the expected entropy is the aleatoric uncertainty only under two conditions: the model is well specified, meaning it contains the truth, and the hypotheses agree, meaning the epistemic uncertainty has collapsed.

In practice, both conditions are shaky. Specifying a model well is hard, and as I discussed in the [introduction](/blog/2026/introduction-to-uncertainty/), a misspecified model can still be confident, because it is confident about the least wrong hypothesis it contains. It is also unclear when the hypotheses agree enough, since there is no threshold on the mutual information. Often, we do not even model several hypotheses, because it adds compute and complexity. And when we do, their disagreement does not only reflect missing data. It also reflects the prior and the approximations we use to compute the posterior.

So the model alone cannot tell us whether its uncertainty matches reality. But every model, Bayesian or not, gives us a prediction $p(y \mid x, \mathcal{D})$, and we can check it against what actually happens. This is what calibration is about.

## Checking Predictions Against Reality

Take a daily temperature forecast. Each day, a model predicts tomorrow's temperature as a 75% [prediction interval](https://en.wikipedia.org/wiki/Prediction_interval), a range that should contain the measured temperature with probability 75%. The figure below shows two models on the same four days.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/temperature_forecast.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Which model would you trust?</b> Two forecasts for the same four days. The narrow intervals of model A contain the measured temperature on only one day, the wider ones of model B on three.
</div>

Narrow intervals are tempting, because they promise a precise forecast. Model A gives such intervals, but only one of four measurements falls inside, where a 75% interval should hold three. It claims more certainty than it has, so it is overconfident. Model B gives wider intervals, and three of four measurements fall inside, as they should. Its intervals are less precise, but they seem to mean what they say. This is the idea behind calibration: when a model says 75%, it should happen 75% of the time.

Four days are, of course, far too few to tell. But even with many more days, a deeper problem remains. Ideally, the prediction $p(y \mid x, \mathcal{D})$ matches the true distribution of the temperature, $p^*(y \mid x)$, on every day $x$. Yet we never see this distribution. Each day gives us only a single measurement from it. Most machine learning models face the same problem. They predict a distribution for each input, but the data usually contain only one outcome per input.

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/one_outcome.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>We never see the truth, only one measurement per day.</b> For each day, the prediction (blue) and the true distribution of the temperature (orange), which we never get to see. All we observe is the measured temperature.
</div>

On Monday, the measurement lies in the upper tail of the prediction. This could be bad luck, or the prediction could be off, and a single day cannot tell us which. The way out is to judge the predictions over many days. But there are many ways to pool days, and as we will see, this choice shapes what the check can tell us.

The simplest way is to pool all days. Consider two models over 60 days. The first follows the season, and its interval is the true one for each day. The second ignores the day. It always predicts the same range, the one that contains 75% of the temperatures measured in the past.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/fixed_range.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>A model can be calibrated and yet ignore the input.</b> Top: an interval that follows the season. Bottom: the same interval for every day. Both contain the measured temperature on 45 of 60 days.
</div>

Both intervals contain the measured temperature on 45 of 60 days, exactly 75%. By this check, both models are calibrated. But the first seems much more useful. The fixed range tells us nothing about tomorrow that we could not have read off past temperatures.

The difference shows once we pool the days differently. Let us split them by season into the 20 coldest, the 20 mildest and the 20 warmest days, and repeat the check in each group.

<div class="row mt-3 justify-content-center">
    <div class="col-md-9 col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/per_group.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Only the seasonal model is calibrated in every group.</b> The share of days on which the 75% interval contains the measured temperature, for cold, mild and warm days.
</div>

The seasonal model still gets 75% in every group. The fixed range contains the temperature on all mild days, but misses it on many cold and warm days. Its 75% overall is just the average of 100% on mild days and much less on the others. So whether a model counts as calibrated depends on how we group the inputs. Pooled over all of them, even a model that ignores the input can pass. This raises the question of which groups to check.

## Grouping by the Prediction

Cold, mild and warm days are groups that only make sense for the weather. To check any model on any task, we need groups that do not depend on the domain. The simplest choice is to group the inputs by what the model predicts.

This is easiest for a yes-or-no event, such as whether a day is warmer than 20&nbsp;°C. From a temperature forecast, we can read off the chance of this event on each day. We then collect all days with a predicted chance between, say, 30% and 40%, and count how many of them were actually warmer. If the model is calibrated, this should be roughly 35%. Plotting this share for every group against the predicted chance gives a reliability diagram, like the ones in the figure below. For a calibrated model, the bars follow the diagonal.

The figure shows a well-known example from the GPT-4 technical report, where this check finds a real problem <d-cite key="openai2023gpt4"></d-cite>. On a multiple-choice question, a language model acts as a classifier. The probabilities it gives to A, B, C and D as the next token are its confidence in each option. Before post-training, GPT-4 is well calibrated. Afterwards, it is overconfident: options to which it gives 80–90% are correct only about half the time.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/llm_calibration.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Post-training breaks the calibration of GPT-4 on multiple choice.</b> Left: the probability of each option letter as the next token is the model's confidence in that option. Middle and right: reliability diagrams of GPT-4 before and after post-training, on a subset of the <a href="https://en.wikipedia.org/wiki/MMLU">MMLU</a> benchmark, redrawn from Figure 8 of the GPT-4 technical report.
</div>

The number in each panel is the expected calibration error (ECE), which summarizes the whole diagram <d-cite key="naeini2015obtaining"></d-cite><d-cite key="guo2017calibration"></d-cite>. It is the gap between prediction and outcome in each group, averaged with the size of the groups as weights:

$$
\mathrm{ECE} = \sum_b \frac{n_b}{n} \left| \bar{y}_b - \bar{p}_b \right|,
$$

where group $b$ holds $n_b$ of the $n$ days, $\bar{p}_b$ is the mean predicted chance in that group, and $\bar{y}_b$ is the share of days that were actually warmer.

Now let us return to the two forecasts from the previous section, this time over many years. The bars of the seasonal model lie close to the diagonal. The fixed-range model predicts the same chance every day, namely 44%, the share of warm days in the past. So all days fall into one group, and in that group, about 44% of the days were indeed warmer.

<div class="row mt-3 justify-content-center">
    <div class="col-md-10 col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/reliability.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>A model that ignores the input puts all days in one group.</b> Reliability diagrams for the chance of more than 20&nbsp;°C, over many years. Each bar shows how often it was warmer among the days in one group, and on the diagonal, this matches the prediction. Below: the share of days in each group, which is its weight in the ECE.
</div>

Its ECE is practically zero, so the fixed-range model passes again. It even beats the seasonal model, whose bars wobble around the diagonal by chance, because each group holds fewer days. Grouping by the prediction lumps together all days that the model treats the same, so it cannot see what the model ignores. So a reliability diagram can show that a model is over- or underconfident, as GPT-4 is after post-training, but not that it ignores useful information.

## Calibration as a Ladder of Groupings

All the checks so far work the same way. They split the days into groups and compare the prediction with the outcomes in each group. They differ only in which groups they use. Finer groups make a stricter check, so we can arrange the checks like the rungs of a ladder.

<div class="row mt-3 justify-content-center">
    <div class="col-md-8 col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/calibration_ladder.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Calibration can be seen as a ladder of groupings.</b> Each box is one way to group the days. A model that passes one check also passes every check connected to it below. The top, a group for every single day, is our goal, but with one outcome per day, it cannot be checked.
</div>

At the bottom, all days form a single group. This is the first check we tried, which both forecasts passed with exactly 75%. One step up, we can group the days using domain knowledge, such as into cold, mild and warm days, or by what the model predicts, as in a reliability diagram. A model that passes either check also passes the bottom one, because the share over all days is just an average of the shares in the groups. This holds as long as all checks ask the same question, such as how often the 75% interval holds.

Neither of the two middle steps is stricter than the other. The fixed-range model passes the check by prediction but fails the check by group. The reverse can also happen. A model can get the average right in every group and still be wrong about individual days. Say the true chance of more than 20&nbsp;°C is 30% on every mild day, but the model says 10% on half of them and 50% on the other half. On average, it predicts the right share, but on the days where it says 50%, it is warm only 30% of the time. A reliability diagram can expose this. To catch both failures, we can combine the two and draw a reliability diagram for each group.

Each step up makes the check harder to pass, but no step reaches the top. That would need a separate group for each day, and each day gives us only one outcome. Finer groups also hold fewer days, so each step up makes the check noisier as well. In practice, a model can pass every check while its uncertainty is wrong for most inputs. As we will see in the next section, proper scores take a different route. They do not group the days at all, and they reward predictions that come closer to the truth.

## Measuring How Close We Are to the Truth

Let us go back to what we actually want. On every day, the predicted distribution should match the true one. A common way to measure how far apart two distributions are is the [Kullback–Leibler (KL) divergence](https://en.wikipedia.org/wiki/Kullback%E2%80%93Leibler_divergence). We could compute it for each day and average it over all days. This average is zero only if the prediction matches the truth on every day, which is the top of the ladder.

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/distance_to_truth.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>What we would like to know is how far the prediction is from the truth.</b> The same three days as before, with the KL divergence between truth and prediction on each day.
</div>

We cannot compute this average, because we never see the truth. Surprisingly, we can still compare models by it. The trick is the negative log-likelihood (NLL), which scores a prediction by the probability it gave to the outcome that actually happened, $-\log p(y \mid x, \mathcal{D})$. Its expected value over all inputs and outcomes splits into two parts:

$$
\underbrace{\mathbb{E}_{x, y \sim p^*}\big[-\log p(y \mid x, \mathcal{D})\big]}_{\text{expected NLL}} = \underbrace{\mathbb{E}_{x, y \sim p^*}\big[-\log p^*(y \mid x)\big]}_{\text{noise}} + \underbrace{\mathbb{E}_{x \sim p^*}\big[\mathrm{KL}\big(p^*(\cdot \mid x) \,\|\, p(\cdot \mid x, \mathcal{D})\big)\big]}_{\text{average KL}}.
$$

The first part is the noise, the aleatoric uncertainty averaged over all inputs. It depends only on the truth, not on the model. The second part is the average KL divergence from above. So if one model has a lower expected NLL than another, it is closer to the truth, by exactly the difference in NLL.

{% details Where the split comes from %}
For a single input $x$ and outcome $y$, we add and subtract $\log p^*(y \mid x)$:

$$
-\log p(y \mid x, \mathcal{D}) = -\log p^*(y \mid x) + \log \frac{p^*(y \mid x)}{p(y \mid x, \mathcal{D})}.
$$

Taking the expectation over the outcome $y \sim p^\*(y \mid x)$ turns the second term into $\mathrm{KL}\big(p^\*(\cdot \mid x) \,\Vert\, p(\cdot \mid x, \mathcal{D})\big)$. Averaging over the inputs $x$ then gives the split above.
{% enddetails %}

The expected NLL is easy to estimate on a validation set, whose pairs $(x_i, y_i)$ are drawn from the truth. Their average NLL is a Monte Carlo estimate, which improves as the set grows. Unlike a calibration check, this does not group the inputs, since each pair is scored by the prediction for its own input.

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/nll_split.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The NLL separates the two forecasts.</b> The expected NLL of both forecasts, split into noise and KL divergence.
</div>

The seasonal model predicts the truth, so its KL divergence is zero and its NLL is just the noise. The fixed-range model passed both the overall check and the reliability diagram, but its NLL is clearly higher. There is a catch, though. In practice, we do not know how large the noise is. So the NLL tells us which model is closer to the truth, but not how close either of them is.

Why does the NLL reward the truth, even though it only ever sees single outcomes? Take a single day on which the temperature follows a Gaussian with a mean of 20&nbsp;°C and a standard deviation of 1&nbsp;°C, so $p^\*(y) = \mathcal{N}(20, 1^2)$. Now imagine many models that all predict the right mean, but each with its own standard deviation $\sigma$, so $p(y) = \mathcal{N}(20, \sigma^2)$. A single outcome can favor the wrong model. If the measured temperature happens to lie very close to 20&nbsp;°C, the narrowest model gets the best NLL, because it put the most probability there. But suppose we could replay the day many times and average the NLL of each model over all outcomes. Then the model with the true standard deviation of 1&nbsp;°C comes out best.

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/replays.gif" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>On average, the truth gets the best NLL.</b> One day, replayed many times. Top: the true distribution of the temperature (orange), the outcomes so far, and two of the models. Bottom: the NLL of each model, for the latest outcome (grey) and averaged over all outcomes so far (blue). With more and more outcomes, the minimum of the average moves to the true standard deviation.
</div>

A score with this property is called [proper](https://en.wikipedia.org/wiki/Scoring_rule): on average, predicting the truth scores best <d-cite key="gneiting2007strictly"></d-cite>. If no other prediction scores equally well, the score is strictly proper. The NLL is strictly proper, which its split also shows (the KL divergence is zero only if the prediction equals the truth).

The NLL is not the only proper score. The [Brier score](https://en.wikipedia.org/wiki/Brier_score) is meant for yes-or-no events, such as whether the temperature rises above 20&nbsp;°C. It is the squared difference between the predicted chance of this event and the outcome, which is 1 if it got warmer and 0 otherwise. But 20&nbsp;°C is an arbitrary threshold. The continuous ranked probability score (CRPS) avoids this choice by computing the Brier score for every threshold and adding them all up.

Each proper score splits into noise and its own distance to the truth. For the NLL, this distance is the KL divergence.<d-footnote>For the Brier score, it is the <a href="https://en.wikipedia.org/wiki/Euclidean_distance#Squared_Euclidean_distance">squared Euclidean distance</a>, and for the CRPS, a distance of the <a href="https://en.wikipedia.org/wiki/Cram%C3%A9r%E2%80%93von_Mises_criterion">Cramér–von Mises</a> type.</d-footnote> All proper scores agree that the truth is best, but since their distances differ, they can rank two imperfect models differently.

Though, not every score that seems reasonable is proper. An obvious choice is the height of the predicted density at the outcome, where higher is better. Yet on average, this score rewards making the prediction as narrow as possible.<d-footnote>On average, the density height of a prediction $p$ is $\int p^*(y)\,p(y)\,dy$, the true density averaged over where the prediction puts its mass. This average is largest if all the mass sits where the true density is highest.</d-footnote>

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/proper_scores.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The NLL is one of many proper scores.</b> The same day as above. Each panel shows one score, averaged over many replays, for each model's standard deviation $\sigma$. The scores have different units, so only the position of the lowest point matters. The three proper scores are lowest at the true standard deviation, while the density height favors the narrowest model.
</div>

So a proper score does what no calibration check can. Given enough validation data, it ranks models by their average distance from the truth across inputs, even though each input gives only one outcome. But since the noise is unknown, it only works in comparison. It tells us which model is closer to the truth, not how close it is. In the next section, we will see that a proper score and a calibration check can even point in opposite directions.

## Calibrated, but Further from the Truth

So far, we considered models that predict the same noise level on every day, like the [two forecasts](#checking-predictions-against-reality) we started with. Now suppose there is less noise while the temperature rises than while it falls, as the orange intervals in the figure below show.

Consider two models that both know the true seasonal mean. Like the earlier forecasts, the first uses one noise level for all days, which makes it [homoscedastic](https://en.wikipedia.org/wiki/Homoscedasticity_and_heteroscedasticity). This level is chosen so that its 75% intervals contain 75% of all days. We check them as before, by splitting the days into cold, mild and warm, and counting how many days fall inside the intervals in each group.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/homoscedastic.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The homoscedastic model passes the calibration check.</b> Top: the temperature over two seasons, with the 75% intervals of the truth (orange) and the model (blue). Bottom: the same with the seasonal mean subtracted, which makes it easier to compare the noise of the model and the truth. Right: the share of days inside the model's 75% interval, for days with cold, mild and warm predictions.
</div>

Why does the homoscedastic model pass? Its intervals are too wide while the temperature rises and too narrow while it falls. But cold, mild and warm days occur on both sides of the season, so in each group, the two errors cancel.

The second model is heteroscedastic. It learns how the noise changes over the season, but it is set up to predict too little noise on every day.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/heteroscedastic.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The heteroscedastic model fails the calibration check.</b> The same as above, for the heteroscedastic model.
</div>

The intervals of the heteroscedastic model hold only 58% of the days in each group, instead of 75%. By the calibration check, the homoscedastic model is clearly better. Yet, as we will see in the next section, the heteroscedastic model is closer to the truth, and so its NLL is lower. It knows on which days the noise is small and on which it is large. It is only wrong about the scale of the noise. The homoscedastic model misses the changing noise entirely, but its errors cancel within each group, so the check cannot see it.

Why does a calibration check prefer the worse model?

## What a Calibration Check Cannot See

A model can be wrong in two ways. It can miss differences between days, like the homoscedastic model, which ignores that some days are noisier than others. Or it can see these differences but get the numbers wrong, like the heteroscedastic model, which predicts too little noise on every day.

To separate the two, we look at all days that get the same prediction and average their truths. For a day $x$, this gives

$$
c(y \mid x) = \mathbb{E}_{x' \sim p^*}\big[\,p^*(y \mid x') \;\big|\; p(\cdot \mid x', \mathcal{D}) = p(\cdot \mid x, \mathcal{D})\big].
$$

With this $c$, the average KL divergence splits as follows <d-cite key="perezlebel2023beyond"></d-cite>:

$$
\underbrace{\mathbb{E}_{x \sim p^*}\big[\mathrm{KL}\big(p^*(\cdot \mid x) \,\|\, p(\cdot \mid x, \mathcal{D})\big)\big]}_{\text{average KL}} = \underbrace{\mathbb{E}_{x \sim p^*}\big[\mathrm{KL}\big(p^*(\cdot \mid x) \,\|\, c(\cdot \mid x)\big)\big]}_{\text{grouping loss}} + \underbrace{\mathbb{E}_{x \sim p^*}\big[\mathrm{KL}\big(c(\cdot \mid x) \,\|\, p(\cdot \mid x, \mathcal{D})\big)\big]}_{\text{calibration loss}}.
$$

The first part is the grouping loss, the distance from $c$ to the truth. It arises when days with different truths get the same prediction, as with the homoscedastic model above. The second part is the calibration loss, the distance from the prediction to $c$. It arises when the prediction does not match what happens on average on these days, as with the heteroscedastic model.<d-footnote>The names can be confusing. The groups behind the grouping loss are formed by the model, which puts days together by giving them the same prediction. The groups on the <a href="#calibration-as-a-ladder-of-groupings">ladder of groupings</a> are chosen by us, to check calibration.</d-footnote>

{% details Why we define c this way %}
For a single day, we can add and subtract $\log c(y \mid x)$ for any density $c$ that is positive wherever the truth $p^\*$ is:

$$
\log \frac{p^*(y \mid x)}{p(y \mid x, \mathcal{D})} = \log \frac{p^*(y \mid x)}{c(y \mid x)} + \log \frac{c(y \mid x)}{p(y \mid x, \mathcal{D})}.
$$

We then take the expectation over $y \sim p^\*(y \mid x)$ and average over all days. The first term always becomes the average KL divergence from $c$ to the truth. But the second term is averaged over outcomes from $p^\*$, while the calibration loss needs outcomes from $c$.

This is where our choice of $c$ comes in. Take a group $G$ of days with the same prediction, and let $c$ be the average truth in this group. We can then write $p(y)$ and $c(y)$ without $x$, and averaging the second term over the group gives

$$
\mathbb{E}_{x \in G}\Big[\int p^*(y \mid x) \log \frac{c(y)}{p(y)} \, dy\Big] = \int \underbrace{\mathbb{E}_{x \in G}\big[p^*(y \mid x)\big]}_{=\, c(y)} \log \frac{c(y)}{p(y)} \, dy = \mathrm{KL}(c \,\|\, p).
$$

The first step works because the logarithm is the same for all days in the group. Averaging over all groups then gives the calibration loss.

This leaves some freedom in how we define $c$. It does not have to average over all days with the same prediction. Smaller groups work too, as long as all days in a group share the same prediction. With a separate group for each day, $c$ is the truth itself, and the whole distance becomes calibration loss. What does not work is a group such as all mild days, because their predictions usually differ, and the first step fails.
{% enddetails %}

The figure below shows both parts for the two models from the previous section.

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/kl_split.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The heteroscedastic model is closer to the truth.</b> The average KL divergence of the homoscedastic model (left) and the heteroscedastic model (right), split into grouping loss and calibration loss. Below: the 75% intervals of the truth and the model over one season, after subtracting the seasonal mean.
</div>

The homoscedastic model gives the same prediction to low-noise and high-noise days with the same mean, so most of its distance is grouping loss. Its calibration loss is small, but not zero, because the average of a narrow and a wide Gaussian is not a Gaussian. The 75% check from the previous section misses this, because it only looks at one interval. The heteroscedastic model gives these days different predictions, so it has no grouping loss at all. Its whole distance is calibration loss, because it predicts too little noise. So it is worse calibrated than the homoscedastic model, but closer to the truth.

Together with the noise from earlier, the expected NLL splits into three parts, as the figure below shows. A proper score sees their sum, but it cannot tell them apart. The noise and the grouping loss are hard to measure on their own, because both depend on the truth on each day, which we never see.

<div class="row mt-3 justify-content-center">
    <div class="col-md-8 col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/puzzle.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Calibration is one piece of the puzzle.</b> The expected NLL splits into noise, grouping loss and calibration loss. A proper score sees all three, while a check that groups by the prediction can only see the last one.
</div>

So why did the calibration check in the previous section prefer the worse model? It split the days into cold, mild and warm. Each of these groups contains both rising and falling days, so the intervals that are too wide and those that are too narrow cancel out, and the grouping loss stays hidden. Had we split the days into rising and falling temperature instead, the check would have exposed the model, because its 75% intervals contain far too many of the rising days and far too few of the falling days. So the groups we choose matter. If we suspect that some inputs behave differently, we should give them their own group when we check calibration.

## Recalibration Is No Substitute for a Better Model

The split into grouping and calibration loss also tells us which part of the distance we can fix after training. For this, we learn a map on held-out data that adjusts each prediction. This is called recalibration. The map only sees the prediction, not the day. Days with different truths that get the same prediction are therefore all changed in the same way. So the grouping loss stays. But the map can reduce the calibration loss. The heteroscedastic model, for example, knows which days are noisy, but it predicts too little noise on all of them. A map that makes every prediction wider fixes this, without changing the model.

For classifiers, a common choice is temperature scaling <d-cite key="guo2017calibration"></d-cite>. It softens or sharpens all predicted probabilities with a single number, which is fitted by minimizing the NLL. For our Gaussian forecasts, the same idea scales the predicted standard deviation by one factor.<d-footnote>More flexible maps exist as well. For regression models, isotonic regression can reshape the whole predictive distribution <d-cite key="kuleshov2018accurate"></d-cite>.</d-footnote> The figure below shows what scaling the standard deviation does to our two models.

<div class="row mt-3 justify-content-center">
    <div class="col-md-8 col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/recalibration.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Recalibration reduces the calibration loss, not the grouping loss.</b> The average KL divergence of both models before and after scaling their standard deviation by one factor.
</div>

For the heteroscedastic model, the scale was the only error. Scaling up its standard deviation turns it into the truth, and its calibration loss disappears. The homoscedastic model also gets wider intervals, and its calibration loss shrinks a little. But its grouping loss stays exactly the same, because a rising and a falling day with the same mean still get the same prediction. To reduce the grouping loss, we need a model that tells these days apart.

Conformal prediction, which I covered in an [earlier post](/blog/2026/conformal-prediction/), has the same limit. It takes the shape of its intervals from the model and only adjusts them, so it cannot fix what the model misses.

## Why Check Calibration at All?

In the previous sections, we have looked at temperatures whose noise changes with the season. While the temperature rises, it stays close to the seasonal mean. While it falls, it varies a lot from one day to the next. Broadly speaking, we considered four models that forecast the next day's temperature. The first ignores where we are in the season, like the [fixed range](#checking-predictions-against-reality) from the beginning of the post. It predicts the same range for every day, the one that holds 75% of past temperatures. The homoscedastic model learns the seasonal mean but uses one noise level for all days. The heteroscedastic model also learns how the noise changes with the season. The last model is the heteroscedastic model after recalibration. The figure below summarizes those models with what we've learned. It shows how the NLL and the 75% check judge each of them.

<div class="row mt-3 justify-content-center">
    <div class="col-md-6 col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/versions.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>The NLL improves from model to model, but the calibration check does not follow.</b> Top: the expected NLL of each model. Bottom: the share of all days inside each model's 75% interval.
</div>

The NLL ranks the models in the order in which they come closer to the truth. The 75% check over all days does not.<d-footnote>Remember that there is a <a href="#calibration-as-a-ladder-of-groupings">ladder</a> of ways to check calibration, and each of them might show a different trend.</d-footnote> It passes the fixed range and the homoscedastic model, but fails the heteroscedastic model, which is better than both. So when we track how a model improves, calibration checks can be very misleading, and a proper score is the better guide.

A proper score has two limits, though. First, the noise is unknown, so the score itself does not tell us much, only in comparison to other models. For instance, the NLL of the recalibrated model equals the noise, but nothing in its value of 1.39 tells us that there is nothing left to gain. Second, the NLL on a validation set is only an estimate. With few days, a small difference between two models can point the wrong way. Thus, the score alone cannot decide and should only be one of many indications. In the end, our own knowledge of the problem has to fill the gaps, so that we make the modelling decisions that bring us closer to the truth.

{% details How noisy is the score on a small validation set? %}
We can see how much this matters by drawing many small validation sets from the truth and looking at how the NLL varies between them. After all, the NLL on a validation set is only a Monte Carlo estimate of the expected NLL, and so it comes with a Monte Carlo error.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/score_noise.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>With few days, the score can rank models the wrong way.</b> Left: the share of validation sets on which the worse of two models gets the lower NLL, for validation sets of different sizes. Right: the NLL of each model on one validation set of a year (365 days), with 95% intervals.
</div>

The homoscedastic and the heteroscedastic model have similar expected NLLs. Even with a whole year of days, the worse of the two still scores better on about one in twelve validation sets.
{% enddetails %}

By contrast, a calibration check has what the score lacks, a known target. A 75% interval should hold 75% of the days, whatever the noise looks like. So the check can judge a single model on its own. When the heteroscedastic model holds only 58%, we know that its intervals are too narrow, and that recalibration is worth trying. The NLL could not tell us that there was more to gain, but the calibration check could.

A passed check, on the other hand, says little, as the fixed range and the homoscedastic model show. Most of their distance to the truth comes from the [grouping loss](#what-a-calibration-check-cannot-see) we discussed earlier, which this check cannot see. This makes calibration a diagnostic rather than a target. In practice, this motivates choosing models by a proper score, and looking at calibration to see what we can still fix.

{% details A calibration plot for regression %}
Earlier in this post, we learned about [reliability diagrams](#grouping-by-the-prediction), which show how calibrated a binary classifier is for different groups of predictions. Since then, we have explored many regression models for temperature forecasting, and it seems indirect to binarize their outputs at many thresholds, as we did for days warmer than 20&nbsp;°C, to assess their calibration across the whole range. Instead, we can check all their intervals at once.

For each day, we ask how likely the model found a temperature below the one we measured. If it predicted 18&nbsp;°C with a standard deviation of 2&nbsp;°C ($\mathcal{N}(y; 18, 2^2)$), and we measured 20&nbsp;°C, this is about 84%. We write it as $u_i = P(y' < y_i)$ for $y' \sim p(y \mid x_i, \mathcal{D})$, which is the predicted cumulative distribution function (CDF) at $y_i$, so $u_i \approx 0.84$ in this example. This is the [probability integral transform](https://en.wikipedia.org/wiki/Probability_integral_transform) (PIT). For a [Gaussian](https://en.wikipedia.org/wiki/Normal_distribution), we can compute it directly. For a model that only gives us samples, such as an ensemble, we can use the share of samples below the measured temperature to estimate the CDF.

The PIT transforms any continuous distribution into a uniform one, if we apply its own CDF. So if the predictions match the truth, the $u_i$ are spread evenly between 0 and 1, and their histogram over all days is flat. The 75% check only asks whether 75% of the days have $u_i$ between 0.125 and 0.875, not how these days are spread within this range.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/pit.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>A flat PIT histogram does not mean a good model.</b> Top: same as before, the 75% intervals of each model and of the truth over one season. Bottom: the PIT histogram of each model.
</div>

Unlike the 75% check, the shape of the histogram shows how a model is wrong, and so what we might fix. The heteroscedastic model is too narrow, so too many days land in the tails, and its histogram has the shape of a U. The homoscedastic model passes the 75% check, but its histogram is not flat. The recalibrated model equals the truth, so its histogram is flat. The last model is the fixed range, which predicts the temperatures of the whole season on every day. Over all days, the temperatures follow this prediction nicely, so its histogram is flat as well. But that does not mean that the prediction is right for any given day, and as we know, this model is far from the truth <d-cite key="gneiting2007probabilistic"></d-cite>. The PIT pools all days, as the 75% check does, so it sits at the bottom of the ladder. It looks at more intervals, but not at more groups.
{% enddetails %}

## The Optimizer's Curse {#the-optimizer-s-curse}

We have gone through a lot of daunting material to build up our understanding of calibration. As a reward, I want to use these last two sections to put our understanding to a practical and insightful stress test. As you will see, though, these insights can also be a bit disappointing. Unfortunately, uncertainty keeps surprising us with how hard it is to get right, no matter how much we have studied and how many tricks we have learned.

To understand why, let's consider the following hypothetical scenario. We want to build a solar plant and have 20 candidate sites to choose from. Each site has a true yearly yield, which we do not know. Measuring it at every site would take years, so we build a probabilistic model that predicts the yield from features we know about the site. We can test such a model on other sites with existing plants that we have monitored for many years. Over all of them, its errors average out to zero, and its 75% intervals hold the true yield at 75% of the sites. Its errors also do not depend on how good a site really is, so a great site is as likely to be over- as underestimated (the model is unbiased).

This sounds like a good model to inform our decision, so we decide to build where the estimate is highest.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/optimizers_curse.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>We build where the estimate is highest, and that estimate is too high.</b> Twenty candidate sites with unknown true yields, sorted by their estimated yearly yield.
</div>

In this example, 15 of the 20 intervals hold the true yield, exactly the 75% we expect. Yet the site we build on yields 21&nbsp;GWh less than estimated, and its interval misses.

This is not bad luck. Each estimate is the true yield plus some error. The highest estimate likely belongs to a site whose error happened to be large and positive. So by picking the highest estimate, we also pick a lucky error. If we simulate this choice many times, each time with 20 new candidate sites, the estimate of the chosen site is 19&nbsp;GWh too high on average, and its interval holds the true yield only 29% of the time. Smith and Winkler called this the optimizer's curse: "we should expect the value of the chosen alternative to be less than its estimate, even if the value estimates are unbiased" <d-cite key="smith2006optimizer"></d-cite>.<d-footnote>In auctions, the same effect is known as the <a href="https://en.wikipedia.org/wiki/Winner%27s_curse">winner's curse</a>. Several companies estimate the value of the same oil field, and the one with the highest estimate wins. So the winner is often the one that overestimated the most.</d-footnote>

The ladder shows what goes wrong. The model passes the check over all sites. But the decision does not look at all sites at once. It looks at the estimates, just as a [reliability diagram](#grouping-by-the-prediction) does. Grouped by the estimate, the model is not calibrated. High estimates are too high, and low estimates are too low.

<div class="row mt-3 justify-content-center">
    <div class="col-md-5 col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/optimizers_curse_bins.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Calibrated over all sites, but not for the site we pick.</b> The true yield against the estimate of each site, over many simulated choices. A perfect estimator would put every site on the diagonal. Over all sites, our estimator is unbiased, but the chosen sites mostly lie below the diagonal, so their estimates are too high.
</div>

Once we know this, we can [recalibrate](#recalibration-is-no-substitute-for-a-better-model) the estimates, for example by pulling each one toward the yields we know from other sites. In this toy example, this would work well, because the model is wrong in the same way at every site. Then the estimate of the chosen site is right on average, and the curse is gone (the mean in the figure above would coincide with the diagonal). In practice, the model is often wrong in different ways at different sites, and as we saw earlier, recalibration cannot fix what differs between them. And even in our example, recalibration keeps the order of the estimates, so we still build on the same site, which is not the best one.<d-footnote>Still, we should not underestimate the value of less surprise. Even though we pick the same site, we would otherwise have overestimated its yield by 19&nbsp;GWh on average. Such a bad surprise can have real consequences if other plans and decisions build on the estimate.</d-footnote>

To build on a better site, we need better estimates, which reduce the spread around the diagonal. In our example, the chosen site yields 7&nbsp;GWh less than the best site, on average. Only a smaller error closes this gap.

<div class="row mt-3 justify-content-center">
    <div class="col-md-5 col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/optimizers_curse_error.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>No magic pill: only better estimates pick better sites.</b> How much less the chosen site yields than the best site, on average, for estimates with different errors.
</div>

So a model can pass the checks we run and still mislead a decision, because the decision groups the predictions in its own way. That is why we should not hand even a good model blindly to decision makers, but check it on the predictions they act on, such as the sites they pick.

## The Portfolio Trap

The optimizer's curse came from how we picked among the predictions. Now we consider the case where a decision is made by combining predictions. Say our company has built solar plants at 20 sites over the years and wants to forecast next year's yield. We make this forecast before the year starts, so we do not know its weather.<d-footnote>This is what sets a forecast apart from an ordinary prediction, as I discussed in an <a href="/blog/2026/good-predictor-not-good-forecaster/">earlier post</a>. The inputs it needs, such as the weather, are not known yet, so they have to be forecast as well, for example by a weather model.</d-footnote> Forecasting the weather a year ahead is hard, so we first build a model that does without it. For each plant, it predicts the plant's usual yield and a 75% interval around it, which covers the variation from both the weather and local effects, such as dust on the panels. Each plant's interval holds the actual yield in 75% of the years, so every plant is calibrated.

The company, however, cares about the total yield of all plants, for example to sell its energy in advance. The simplest way to forecast it is to add up the plant forecasts as if the plants were independent.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/shared_weather.png" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Each plant is calibrated, but the portfolio is not.</b> The yearly yield over 20 years, with the 75% interval of the forecast. Left: one plant. Right: all 20 plants together, forecast by adding up the plant forecasts as if the plants were independent.
</div>

In this example, the portfolio interval holds in only 5 of the 20 years. And indeed, over many simulated years of our toy world, it holds only about a quarter of the time, far from the 75% it promises.

The reason is that the plants are not independent given the inputs of our model. They share drivers, such as the weather. In a cloudy year, every plant yields less at the same time. We can think of each plant's yield as its usual yield, plus the weather of the year, which all plants share, plus local effects, which are independent from plant to plant.<d-footnote>For simplicity, the weather here is one number per year for the whole country, such as its total hours of sunshine. Differences in the weather between sites count as local effects.</d-footnote>

When we add up independent deviations, they partly cancel, because one plant's bad luck is offset by another plant's good luck. A shared deviation does not cancel. It adds up over all plants. So the spread of the total grows with the number of plants, and not with its square root, as the independent sum assumes (the hidden example after the figure below gives some intuition on this). For 20 plants, the actual standard deviation of the total is 184&nbsp;GWh, while the forecast above assumed 54&nbsp;GWh.

<div class="row mt-3 justify-content-center">
    <div class="col-md-5 col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/shared_weather_std.png" class="img-fluid rounded z-depth-1 d-block mx-auto" max-width="90%" %}
    </div>
</div>
<div class="caption">
    <b>A cloudy year hits every plant at once.</b> The standard deviation of the total yield against the number of plants. When the model does not know the weather, treating the plants as independent hides most of the uncertainty of the portfolio.
</div>

{% details Why a shared error adds up %}
Say each year is either good, with 10&nbsp;GWh more than usual, or bad, with 10&nbsp;GWh less, and both are equally likely. For one plant, the yield deviates by $+10$ or $-10$, so the variance is 100 and the standard deviation is 10&nbsp;GWh.

Now take two plants. If they share the weather, they are always good or bad together, and the total deviates by $+20$ or $-20$. The variance is 400, and the standard deviation is 20&nbsp;GWh. If each plant had its own weather, there would be four equally likely cases, with deviations of $+20$, $0$, $0$ and $-20$. In half of the years, the two plants cancel. The variance is 200, and the standard deviation is only 14&nbsp;GWh.

In general, if the weather has a standard deviation $\sigma_w$ and the local effects have $\sigma_\ell$, the total of $n$ plants has the variance<d-footnote>Each plant's yield is $y_i = m_i + w + e_i$, with its usual yield $m_i$, the shared weather $w$ and its local effect $e_i$. The usual yields are fixed, and the weather and the local effects are all independent, so $\mathrm{Var}\big[\sum_i y_i\big] = \mathrm{Var}[n w] + \sum_i \mathrm{Var}[e_i] = n^2 \sigma_w^2 + n \sigma_\ell^2$, where the last step uses $\mathrm{Var}[a X] = a^2\, \mathrm{Var}[X]$.</d-footnote>

$$
\mathrm{Var}\Big[ \sum_{i=1}^n y_i \Big] = n^2 \sigma_w^2 + n \sigma_\ell^2.
$$

The shared part grows with $n^2$, so its standard deviation grows with $n$. The independent part grows with $n$, so its standard deviation grows only with $\sqrt{n}$.
{% enddetails %}

I call this the portfolio trap. Adding more plants seems to spread the risk, but the shared weather hits all of them at once, so the risk of the total shrinks much less than we expect.

There are two ways out that we outline below. The first drops the independence assumption, without needing a weather forecast. The second feeds a weather forecast into the model, so that the plants become independent given the weather. Only the second gives the model more information about next year, so only the second can shrink the uncertainty. The first only makes sure that the uncertainty is honest.

For the first option, we look at past years. For each year, we average how far the plants were from their usual yield. The local effects mostly cancel in this average, so it mostly reflects the weather of that year. We then split each plant's spread into a shared part, which varies as much as these averages did, and a local part for the rest. To forecast the total, we draw the shared part once for the year, use the same draw for all plants, and add them up. Repeating this for many draws gives a forecast of the total that is calibrated, but wide.

For the second option, we have to keep in mind that the weather forecast is itself uncertain, and this uncertainty has to carry through our model. One way is to draw many possible weathers from the forecast, say one that expects a cloudy year, predict each plant given each draw, and add up the plants. Averaging the resulting predictive distributions of the total over all draws gives the final forecast. Another is a model that takes the whole weather forecast distribution as input. Either way, the forecast of the total shifts toward a lower yield and becomes narrower. If the weather forecast is calibrated, and our model correctly captures the distribution of plant yields given the weather, the resulting forecast of the total is calibrated as well.

<div class="row mt-3 justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/posts/calibration/shared_weather_forecast.gif" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <b>Both forecasts of the total are calibrated, but only the one with a weather forecast is narrower.</b> Grey: the first option, which draws the weather from past years. Blue: the second option, which draws it from a weather forecast that expects a cloudy year. Left: the weather of the year. Right: the resulting forecasts of the total yield. Each draw from the weather forecast gives a narrow forecast of the total (light blue), and averaging many draws gives the full forecast.
</div>

So, as with the optimizer's curse, a model can pass every check on its own predictions and still mislead a decision that uses them. A check on a single plant compares that plant's forecasts with its yields, so it cannot see that the plants share a driver behind part of their aleatoric uncertainty.<d-footnote>Similar problems have had real-world consequences. For instance, take US election polls. Think of the states as the plants and the elections as the years. Over many elections, the polls do not lean toward either party, but within one election, the states tend to miss in the same direction. In 2016, the polls had Clinton ahead in Pennsylvania, Michigan and Wisconsin, and Trump won all three <d-cite key="kennedy2018evaluation"></d-cite>. Another example is the 2008 financial crisis. Here, mortgages are the plants, and bundles of them are the portfolios. Before the crisis, banks sold slices of such bundles, and the safest slice only lost money if many loans defaulted together. Even if each loan's chance of default was right, a downturn hits all loans at once, like a cloudy year. So the AAA rating of the safest slice hinged on how strongly defaults move together, and small errors there made it much riskier than it looked <d-cite key="coval2009economics"></d-cite>.</d-footnote> That is why we should also check the forecast that the decision relies on, here the one for the total yield of all plants.

## Calibrated Doesn't Mean Useful {#calibrated-doesn-t-mean-useful}

Our ultimate goal is to capture aleatoric uncertainty, and calibration is just a practical means to that end. We have seen that calibration checks can fool us in many ways. They are indicators that something is off, but a passed check does not mean much without proper context. A check pools the outcomes of many inputs, so a model that ignores the input, like the fixed range, can pass it perfectly. And a model that is closer to the truth, like the heteroscedastic one, can fail it. We can climb the [ladder of groupings](#calibration-as-a-ladder-of-groupings) to make the check stricter, but a finer group holds less validation data, so the check also becomes noisier.

Proper scores avoid the grouping altogether. They rank models by their average distance from the truth across inputs, but since the noise is unknown, we never know how low a score can go. So calibration still helps as a diagnostic, because its target is known.

A good score only comes once the model has learned enough. Where a model's epistemic uncertainty is still high, we cannot expect its prediction to match the truth. Its uncertainty then tells us that it does not know yet, which is additional information to take into account when we decide.

In the end, predictions should serve decision making, and as I argued in my [introduction](/blog/2026/introduction-to-uncertainty/), we should not forget to take the decision into account when we validate a model. Even a model that passes all our checks can mislead a decision, because the decision may use its predictions in a way that the checks did not look at. For instance, with the optimizer's curse, the model was calibrated over all sites, but by picking the highest estimate, we also picked a lucky error. And with the portfolio trap, every plant was calibrated, but the total was not, because the plants share drivers that contribute to their individual aleatoric uncertainty. So, before decision makers can rely on our models, we need to understand and reason about how our checks can fail us.
