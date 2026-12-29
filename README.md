# Conv-GRU: personalized insulin and meal recommendations

**A small neural network that recommends insulin or carbohydrate amounts for people with type 1 diabetes**

Presented at IEEE EMBC 2026, Toronto.

![Animated glucose monitor board: six hours of readings, a forecasting horizon from 30 to 90 minutes, masked time steps, trend and detail, and model sizes](assets/overview.gif)

**[Open the interactive guide](https://farizanai.github.io/conv-gru/)** to explore the task, the network, the training method and the results.

> **For research only.** This is not a medical device and must not be used to choose an insulin dose or a meal.

> **Status:** Code is being prepared for release. This page currently describes the method and results.

## What it does

A forecasting model asks where glucose is heading. Conv-GRU works the other way: it starts from a glucose target and a forecasting horizon of 30 to 90 minutes, then recommends the amount that should get there.

| Situation | Recommendation |
|---|---|
| A meal is planned | Units of bolus insulin to take before it |
| No bolus is taken | Grams of carbohydrate to eat |

## How it works

![Network diagram: six-hour history feeds a temporal refiner and a GRU, a second GRU reads later events, and dense layers give the answer](assets/architecture.png)

- **GRU 1** reads the six-hour history in order.
- **Temporal refiner** builds a filter for each input and balances slow trends against quick changes, at linear cost.
- **GRU 2** reads any other meals or doses before the target time.
- **Dense layers** combine these with the target, the timing and the person's time-of-day average.

### Temporal refiner

A filter $f$ is generated for each sample, then low-frequency and high-frequency parts are balanced with learned weights.

$$
\begin{aligned}
y_{\mathrm{LF}} &= \lambda_l \odot \Big[ \Big( \sum_k x_k \cdot f_k \Big)(\alpha + 1) - \alpha \odot \mathrm{AAP}(x) \Big] \\
y_{\mathrm{HF}} &= x \odot (\lambda_h + 1) \\
y &= y_{\mathrm{LF}} + y_{\mathrm{HF}}
\end{aligned}
$$

### Training with temporal masking

Two copies of each history, $x_1$ and $x_2$, have a random 15% of their time steps hidden. The model $F$ learns to give the same answer for all three.

$$
\mathcal{L} = \mathcal{L}_{\mathrm{MSE}}(y_0, y) + \gamma \left[ \mathcal{L}_{\mathrm{KLD}}(y_1, y_0) + \mathcal{L}_{\mathrm{KLD}}(y_2, y_0) \right], \qquad \gamma = 0.2
$$

## Performance

Errors are the gap between the recommended amount and the amount the person recorded. Lower is better.

**Insulin for a meal (units)**

| Method | RMSE, no other events | MAE, no other events | RMSE, other events | MAE, other events |
|---|---:|---:|---:|---:|
| Overall average | 3.00 | 2.35 | 3.04 | 2.39 |
| Time-of-day average | 2.87 | 2.21 | 2.90 | 2.25 |
| Chained-LSTM | 0.94 | 0.67 | 1.00 | 0.73 |
| N-BEATS | 0.85 | 0.61 | 1.06 | 0.78 |
| Conv-GRU | **0.236** | **0.122** | **0.44** | **0.224** |

**Carbohydrate only (grams)**

| Method | RMSE, no other events | MAE, no other events | RMSE, other events | MAE, other events |
|---|---:|---:|---:|---:|
| Overall average | 15.92 | 13.71 | 14.66 | 12.19 |
| Time-of-day average | 15.55 | 13.45 | 14.27 | 11.93 |
| Chained-LSTM | 13.75 | **10.92** | 14.94 | 12.57 |
| N-BEATS | 14.52 | 11.78 | 14.17 | 11.47 |
| Conv-GRU | **12.94** | 11.29 | **12.70** | **10.87** |

As reported in the paper, on the OhioT1DM dataset, averaged over 10 training runs. Chained-LSTM and N-BEATS results come from earlier studies. OhioT1DM requires a data use agreement, so no participant data is included here.

## For code or collaboration

Please send an email at fariza.eee17.buet@gmail.com

**Model size**

| Model | Parameters | Size |
|---|---:|---:|
| Conv-GRU | **19.8K** | **0.08 MB** |
| Chained-LSTM | 28.9K | 0.12 MB |
| N-BEATS | 208.7K | 0.83 MB |

## Citation

```bibtex
@inproceedings{siddiqua2026convgru,
  title     = {Parameter-Efficient Convolutional GRU Network with Temporal Regularization for Personalized Prandial Recommendations in Glycemic Control},
  author    = {Siddiqua, Fariza and Roy, Krishna Chandra and Gurovich, Alvaro N. and Islam, Syed Kamrul and Shuvo, Md Maruf Hossain},
  booktitle = {IEEE Engineering in Medicine and Biology Society Conference (EMBC)},
  year      = {2026}
}
```

## License

To be added with the code release.
