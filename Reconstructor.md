# About

Restores original data from smoothed data with 100% accuracy when the smoothing algorithm along with its parameters is perfectly known.

A mathematically perfect "anti-hardware-smoothing."

## Installation

Download Reconstructor from [latest releases](https://github.com/X9VoiD/VoiDPlugins/releases/latest). (No official release yet so download it from [here](https://github.com/X9VoiD/VoiDPlugins/actions) and use OTD [dev build](https://github.com/InfinityGhost/OpenTabletDriver/actions?query=event%3Apush))

Then copy zip contents to:

| Platform | Path |
| :-- | :-- |
| Windows | `%localappdata%\OpenTabletDriver\Plugins` |
| Linux | `~/.config/OpenTabletDriver/Plugins` |
| MacOS | `$HOME/Library/Application Support/OpenTabletDriver/Plugins` |

## Configuration

Most of the explanation for the configurations are available as a tooltip. More information about moving averages can be found [here](https://en.wikipedia.org/wiki/Moving_average). Scroll down to the end for steps to achieving optimal configuration.

# Technical Details

Below are the in-depth explanation and proofs to how and why Reconstructor works, explained through showing the derivation for the reconstruction of original data from smoothed data.

## How it works

Tablets with smoothing employ some form of noise reduction to improve *drawing experience* at the cost of some latency. Reconstructor works by assuming that the smoothing algorithm done by the tablet's hardware is some form of moving average.

As a sidenote, hawku's smoothing is a form of *exponential moving average*.

For the following equations, we will have to define several variables as the following:

![](https://latex.codecogs.com/svg.latex?\inline&space;S_n) is the smoothed data

![](https://latex.codecogs.com/svg.latex?\inline&space;x_n) is the original data

![](https://latex.codecogs.com/svg.latex?\inline&space;N) is the amount of samples to consider, or alternatively, the window of the moving average

![](https://latex.codecogs.com/svg.latex?\inline&space;w) is the weight applied by exponential moving average (EMA)

## Reverse MA

### Math

Moving average (MA) is defined as:

![](https://latex.codecogs.com/svg.latex?\Large&space;S_n=\frac1N\sum_{i=0}^{N-1}x_{n-i})

And the following is the derivation process to get ![](https://latex.codecogs.com/svg.latex?\inline&space;x_n) back:

![](https://latex.codecogs.com/svg.latex?\Large&space;NS_n=\sum_{i=0}^{N-1}x_{n-i})

![](https://latex.codecogs.com/svg.latex?\Large&space;NS_n=x_n+\sum_{i=1}^{N-1}x_{n-i})

![](https://latex.codecogs.com/svg.latex?\Large&space;x_n=NS_n-\sum_{i=1}^{N-1}x_{n-i})

### Code

```cs
private static Vector2 ReverseMAFunc(IEnumerable<Vector2> trueHistory, Vector2 input, int window)
{
    Vector2 sum = new Vector2();
    foreach (var item in trueHistory)
        sum += item;

    return (input * window) - sum;
}
```

## Reverse EMA

### Math

Exponential Moving Average (EMA) is recursively defined as:

![](https://latex.codecogs.com/svg.latex?%5CLarge%20S_n=S_%7Bn-1%7D&plus;w(x_n-S_%7Bn-1%7D))

And the following is the derivation to get ![](http://latex.codecogs.com/svg.latex?x_n) back:

![](https://latex.codecogs.com/svg.latex?\Large&space;\frac{S_n}{w}=\frac{S_{n-1}}{w}+x_n-S_{n-1})

![](https://latex.codecogs.com/svg.latex?\Large&space;x_n=\frac{S_n-S_{n-1}}{w}+S_{n-1})

### Code

```cs
private static Vector2 ReverseEMAFunc(Vector2 currentEMA, Vector2 lastEMA, float weight)
{
    return ((currentEMA - lastEMA) / weight) + lastEMA;
}
```

# Optimal Window/Weight

A good starting point is Reverse EMA 0.5.

@[AbstractQbit](https://github.com/AbstractQbit)

> Right now the best you can do when finding EMA weight is try and find a minimal value that doesn't overshoot. You can test overshoot by placing some object with an angle on the tablet, holding it firmly and ramming the corner with your pen at a high speed, preferably in a way that makes pen tip stop suddenly. If the cursor on screen bounces back when stopping, it overshoots.

![](https://github.com/X9VoiD/aaa/blob/master/ema.gif)

# Acknowledgement

Big thanks to [InfinityGhost](https://github.com/InfinityGhost) for the initial idea about reversing the hardware smoothing itself instead of compensating for it through predictions.