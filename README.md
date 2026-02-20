# Internal SL Manager (MetaTrader 5)

Hidden Stop Loss Manager for MetaTrader 5 - Protects your positions against stop hunting by keeping the stop loss invisible to the broker.

## Features

- **Hidden SL** - Broker sees no stop loss order; the EA monitors internally and closes at the level
- **R-Multiple System** - Works with R-multiples instead of fixed pip values
- **CSV-Based Trailing** - Fully configurable trailing levels via CSV input
- **Multi-Trade Dashboard** - Shows all managed trades with entry, current price, SL level and R-multiple
- **Symbol Filter** - Monitor all symbols or only the current chart symbol
- **Unmanaged Trade Display** - Shows trades without risk comments for awareness

## How It Works

1. Load the EA on any chart
2. Open a trade with comment `risk=1.5` (for 1.5% account risk)
3. The EA automatically detects the trade and calculates R-levels
4. At -1R the position is closed (loss limit)
5. If trailing is enabled, the SL is moved up at configured R-levels

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| MagicNumber | 0 | Filter by magic number (0 = all trades) |
| RefreshMs | 500 | Check interval in milliseconds |
| Slippage | 10 | Max slippage in points |
| TrailAtR | 2.0,3.0,4.0,5.0 | Trail SL at these R-multiples |
| TrailToR | 0.0,1.5,3.0,4.5 | Move SL to these R-values |
| InternalOnly | true | Hidden SL (true) or visible to broker (false) |
| ShowDashboard | true | Show dashboard on chart |
| ShowAllSymbols | false | All symbols or chart symbol only |

## Trailing Examples

| Setup | TrailAtR | TrailToR | Effect |
|-------|----------|----------|--------|
| No trailing | *(empty)* | *(empty)* | SL stays at -1R |
| Conservative | 3.0,5.0,7.0 | 0.0,2.0,5.0 | Late trailing, wide stops |
| Aggressive | 1.0,1.5,2.0 | 0.0,0.5,1.0 | Early trailing, tight stops |
| Break-even at 2R | 2.0 | 0.0 | Move SL to entry at 2R |

## Installation

1. Copy `InternalSLManager.mq5` to `MQL5/Experts/` in your MetaTrader 5 data folder
2. Compile in MetaEditor or restart MT5
3. Drag the EA onto any chart
4. Enable "Allow Algo Trading"

## License

MIT License - Free to use, modify and distribute.

## Author

[KruegerAlgorithms](https://kruegeralgorithms.com)
