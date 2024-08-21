## Basic workings

Sunflow is capable of applying technical indicators to give advice on a buy. It uses many technical indicators and combines that all into an advice value that ranges between -1.00 and +1.00. You can use the config file to set the advice values.

```
# Technical indicators
indicators_enabled  = False        # Use technical indicators as buy indicator
indicators_minimum  = -0.40        # Minimum advice value
indicators_maximum  = +0.60        # Maximum advice value
```
Now consider how the value of an asset moves and imagine it is a perfect sinus wave. Imagine you are looking at the chart of a symbol, where the value moves up and down.
![image](https://github.com/user-attachments/assets/d7944200-2343-4275-b81c-9715a5c24548)

### Example tops and bottoms

When you set the technical indicators advice value between 0.00 and +1.00 Sunflow will buy in the blue area, the tops. If you set it to -1.00 and 0.00 Sunflow will buy in the red area, the bottoms. 

![image](https://github.com/user-attachments/assets/31b75d25-f2f0-4af8-b90d-ee16e73f9ce4)

### Example ranging

When you set the minimum to -0.50 and the maximum to +0.50 Sunflow will depict the behavior as shown below, only trying to buy in the blue areas. This is typical behavior for a grid bot, trying to buy when the price is ranging.

![image](https://github.com/user-attachments/assets/4ea2fb3c-659d-4b24-a488-33a37d794e44)

## Summary
Technical indicators can be used by Sunflow to determine where to buy on the wave that an asset creates. It is not capable of determining the direction of a wave, does the asset go down in value, or does it go up. 