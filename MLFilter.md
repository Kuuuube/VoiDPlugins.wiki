## About

MLFilter is a general purpose filter which uses machine learning techniques to process cursor points of up to N samples and M degree of complexity. It can be configured to be used as a latency compensation filter, a low latency cursor correction filter, or a smart smoothing filter.

* [Jump to recommended settings.](https://github.com/X9VoiD/VoiDPlugins/wiki/MLFilter#recommended-range-for-settings-for-200hz-tablets)

## Installation

Download the plugins from [latest releases.](https://github.com/X9VoiD/OTDPlugins/actions)

## Configuration Help

These are the different configuration knobs for the filter.

### Offset

Amount of time in milliseconds to offset the prediction for the next point.

* Zero Offset - Filter will apply low latency cursor correction.
* Positive Offset - Filter will try to predict future cursor position.
* Negative Offset - Filter will delay cursor position to smooth out movement.

> *High positive offset may result in inaccurate and erratic cursor movement.*  

> *High negative offset does not guarantee smoother cursor movement.*

### Samples

Determines how long of a history to keep to feed into the filter.

A sample is defined as an update in cursor position.

* `Sample count` is generally a trade-off between CPU usage and accuracy.  

> *Sample must be Degree +1!*

### Complexity

Determines the complexity of prediction to compute by the filter.

> *Higher complexities might require normalization to work correctly.*

### Weight

Determines how much more important the later samples will be. This modifies how strict the MLFilter is with overshooting.

* A Weight 2 for example will say that the later samples will be two times more important.

> *A high _Weight_ like 1.5 might introduce jagged edges on the cursor.*

> *A low _Weight_ like 1.1 below will cause overshooting when using with low _Complexity_.*

### Normalize

Determines whether to convert cursor position scale to a maximum of 1. Helps with stability when using high complexity and sample count.
> *_Screen Width_ and _Screen Height_ have to be configured if turning on normalization.*

### Averaging Samples

Determines the amount of points to average from the output of the filter.
> _Affects latency._

### Feed to Filter

If enabled, averaging will happen _before_ the filter instead of _after._

## Recommended Range for Settings (for 200hz+ tablets)

| Settings | Min Recommended Value | Max Recommended Value | Default Value |
| :--- | :--- | :--- | :--- |
| Offset | -10 | 10 | **0** |
| Samples | 12 | 25 | **20** |
| Complexity | 1 | 2 | **2** |
| Weight | 1.2 | 1.5 | **1.4** |
| Normalization | _n/a_ | _n/a_ | **Yes** |
| Averaging Samples | 0 | 4 | **0** |
| Feed to Filter | _n/a_ | _n/a_ | **No** |
