# Intro

Smart contracts do not work with floating point representations of numbers, but fixed point data types [int](https://tezos.gitlab.io/michelson-reference/#type-int) and [nat](https://tezos.gitlab.io/michelson-reference/#type-nat). That's why [fixed-point arithmetic](https://en.wikipedia.org/wiki/Fixed-point_arithmetic) is used to represent *fractional values*. As a result, precision loss is expected in any computation with smart contracts that involve division operations. 

Precision loss affects the reward calculations and becomes _noticeable_ in the final reward calculation for delegators. By choosing a *scaling factor* in the fixed-point arithmetic, the loss can be reduced to a *negligible* size. The scaling factor was determined on the basis of typical values used for both token contracts, the *staked* and *reward* token contract. This article goes in depth how this is calculated.

# Division in the token farm

There are two functions where division occurs, specifically in [updatePool()](https://github.com/StakerDAO/token-farm/blob/dev/contracts/partials/farm/updatePool.religo#L35) and [calculateReward()](https://github.com/StakerDAO/token-farm/blob/dev/contracts/partials/farm/calculateReward.religo#L9).

```javascript
contracts/partials/farm/updatePool.religo
...
let accumulatedRewardPerShare = storage.farm.accumulatedRewardPerShare + reward * fixedPointAccuracy / contractBalance;
...
```

```javascript
contracts/partials/farm/calculateReward.religo
...
let delegatorReward = accumulatedRewardPerShare * delegatorRecord.lpTokenBalance;
// remove precision
let delegatorReward = delegatorReward / fixedPointAccuracy;
```

## Precision loss

When the quantity `reward / contractBalance` is an irreducible fraction (e.g. 1/3), a small loss propagates in the reward computation. Consider the case where `reward = 100` and `contractBalance = 3`. Here, the `accumulatedRewardPerShare` would be `33.33333...`. Remember, we can't use floating point representations in smart contracts. The table below shows cases in **bold** where all numbers after the decimal point '.' (radix point) are removed. 

|          reward         | contractBalance | accumulatedRewardPerShare | lpTokenBalance (share) | delegatorReward               | loss                   |
|:-----------------------:|:---------------:|---------------------------|:----------------:|----------------------|------------------------|
|           100           |        3        | 33.33333...               |        3       | 99.99999... = ~100         | ~0                     |
|           100           |        3        | 33.33333                  |        3       | 99.99999             |  0.000001              |
|           100           |        3        | **33**                      |        3       | 99                   |  1                     |

In this case a delegator would notice a discrepancy. When attempting to withdraw, instead of the expected `100`, the delegator would only receive `99`.

## Scaling factor aka. `fixedPointAccuracy`

Before we dive into this, it is important to know the decimals of the token contracts in the setup. Reward and LP token contracts can have different decimal precision. For example, this token farm uses `18 decimals` for the `reward token` and `6 decimals` for the `LP token`.
While a wallet UI only shows `1` reward token, the smart contract's storage saves that value with `1,000,000,000,000,000,000`, likewise `1` LP token is `1,000,000`.

```json
./decimals-config.json
{
    "fixedPointAccuracy": 1000000,
    "rewardToken": 1000000000000000000,
    "lpToken": 1000000
}
```

We already know that the division computation in smart contracts removes all numbers after the decimal point '.'. This poses a problem when the dividend is small compared to the divisor. Eg. 1/3 = 0.333... => 0 or 1/300 = 0,00333... That's why we are [multiplying](https://github.com/StakerDAO/token-farm/blob/dev/contracts/partials/farm/updatePool.religo#L35) the dividend with a scaling factor. The resulting value carries precision that is valuable in other calculations of our smart contract. Eg. 1*100/3 => 33 or 1*1000/300 => 3 However, we also need to [remove](https://github.com/StakerDAO/token-farm/blob/dev/contracts/partials/farm/calculateReward.religo#L9) the scaling factor to maintain the decimal precision for the reward token. We do this at the end of all calculations.

In our token setup the `dividend (reward token)` is a very big number compared to the `divisor (LP token)`. That's why a `scaling factor (fixedPointAccuracy)` of `1,000,000` is enough. We came to this value by running calculations and tweaking the scaling factor to a value, where rewards have a negligible precision loss for delegators.

```
reward * fixedPointAccuracy / contractBalance
dividend / divisor
```

