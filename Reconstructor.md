# About

Restores original data from smoothed data with 100% accuracy when the smoothing algorithm along its parameters is perfectly known.

A mathematically perfect "anti-hardware-smoothing."

## Installation

Download Reconstructor from [latest releases](https://github.com/X9VoiD/VoiDPlugins/releases/latest).

Then copy zip contents to:

| Platform | Path |
| :-- | :-- |
| Windows | `%localappdata%\OpenTabletDriver\Plugins` |
| Linux | `~/.config/OpenTabletDriver/Plugins` |
| MacOS | `$HOME/Library/Application Support/OpenTabletDriver/Plugins` |

## Configuration

Most of the explanation for the configurations are available as a tooltip. More information about moving averages can be found [here](https://en.wikipedia.org/wiki/Moving_average).

# Technical Details

Below are the in-depth explanation and proofs to how and why Reconstructor works, explained through showing the derivation for the reconstruction of original data from smoothed data.

## How it works

Tablets with smoothing employ some form of noise reduction to improve *drawing experience* at the cost of some latency. Reconstructor works by assuming that the smoothing algorithm done by the tablet's hardware is some form of moving average.

As a sidenote, hawku's smoothing is a form of *cumulative moving average*.

For the following equations, we will have to define several variables as the following:

![](https://latex.codecogs.com/svg.latex?\inline&space;S_n) is the smoothed data

![](https://latex.codecogs.com/svg.latex?\inline&space;x_n) is the original data

![](https://latex.codecogs.com/svg.latex?\inline&space;N) is the amount of samples to consider, or alternatively, the window of the moving average

![](https://latex.codecogs.com/svg.latex?\inline&space;w) is the weight applied by exponential moving average (EMA) or modified cumulative moving average (MCMA).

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

## Reverse CMA

### Math

Cumulative Moving Average (CMA) is recursively defined as:

![](https://latex.codecogs.com/svg.latex?\Large&space;S_n=S_{n-1}&plus;\frac{x_n-S_{n-1}}{N})

And the following is the derivation to get ![](http://latex.codecogs.com/svg.latex?x_n) back:

![](https://latex.codecogs.com/svg.latex?\Large&space;NS_n=NS_{n-1}+x_n-S_{n-1})

![](https://latex.codecogs.com/svg.latex?\Large&space;x_n=NS_n-NS_{n-1}+S_{n-1})

![](https://latex.codecogs.com/svg.latex?\Large&space;x_n=N(S_n-S_{n-1})+S_{n-1})

### Code

```cs
private static Vector2 ReverseCMAFunc(Vector2 currentCMA, Vector2 lastCMA, int window)
{
    return (window * (currentCMA - lastCMA)) + lastCMA;
}
```

## Reverse MCMA

### Math

Modified Cumulative Moving Average (MCMA) is the same as CMA but rewritten to use weights instead of windows:

![](https://latex.codecogs.com/svg.latex?\Large&space;S_n=S_{n-1}+w(x_n-S_{n-1}))

And the following is the derivation to get ![](http://latex.codecogs.com/svg.latex?x_n) back:

![](https://latex.codecogs.com/svg.latex?\Large&space;\frac{S_n}{w}=\frac{S_{n-1}}{w}+x_n-S_{n-1})

![](https://latex.codecogs.com/svg.latex?\Large&space;x_n=\frac{S_n-S_{n-1}}{w}+S_{n-1})

### Code

```cs
private static Vector2 ReverseMCMAFunc(Vector2 currentMCMA, Vector2 lastMCMA, float weight)
{
    return ((currentMCMA - lastMCMA) / weight) + lastMCMA;
}
```

## Reverse EMA

### Math

Exponential Moving Average (EMA) is recursively defined as:

![](https://latex.codecogs.com/svg.latex?\Large&space;S_n=wx_n+S_{n-1}(1-w))

And the following is the derivation to get ![](http://latex.codecogs.com/svg.latex?x_n) back:

![](https://latex.codecogs.com/svg.latex?\Large&space;wx_n=S_n-S_{n-1}(1-w))

![](http://latex.codecogs.com/svg.latex?%5CLarge%20x_n=%5Cfrac%7BS_n-S_%7Bn-1%7D(1-w)%7D%7Bw%7D)

### Code

```cs
private static Vector2 ReverseEMAFunc(Vector2 currentEMA, Vector2 lastEMA, float weight)
{
    return (currentEMA - (lastEMA * (1 - weight))) / weight;
}
```