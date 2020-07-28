# About

ExpASFilter is a general purpose filter which uses machine learning techniques to process cursor points of up to N samples and M degree of complexity. It can be configured to be used as a latency compensation filter, or a low-latency jitter-reduction filter.

# Installation

Download the plugins from [latest releases.](https://github.com/X9VoiD/OTDPlugins/actions)

# Configuration Help

These are the different configuration knobs for the filter.


### Offset
Amount of time in milliseconds to offset the prediction for the next point.    

* Zero Offset - Filter will apply low latency cursor correction.
* Positive Offset - Filter will try to predict future cursor position.
* Negative Offset - Filter will delay cursor position to smooth out movement.
> *Over compensating may result in inaccurate and erratic cursor movement.*    
   

### Samples
Determines how long of a history to keep to feed into the filter.    

A sample is defined as an update in cursor position.    

* `Sample count` is generally a trade-off between CPU usage and accuracy.  
    
> **Sample must not be lower than Complexity +1!**    
    
> Greater than 50 samples might cause arithmetic overflow (cursor stuck on upper right part of screen)

### Complexity
Determines the complexity of prediction to compute by the filter.    
    
> **Higher complexities might require normalization to work correctly and is hard to configure correctly.**
    
### Weight
Determines how important the latest cursor position is. (Cumulative Multiplication)
N weight means latest cursor position is N times more important than previous positions.

> High weight values like 2 helps in preventing slow overshoot correction.    
    
> A weight of 1 will smooth the cursor.

### Normalize
Determines whether to convert cursor position scale to a maximum of 1. Helps when using high complexity    
> **_Screen Width_ and _Screen Height_ have to be configured if turning on normalization**
    

## Recommended Settings (for 200+hz tablets)

| Settings | Value |
| :--- | :--- |
| Offset | 0 |
| Samples | 30 |
| Complexity | 2 |
| Weight | 2 |
| Normalization | Yes |