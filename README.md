# AI Portfolio Diversification Analyzer

A comprehensive portfolio diversification system that analyzes NYSE equity data to optimize investment strategies using multi-agent approaches and advanced financial metrics.

## Overview

This project implements a sophisticated portfolio optimization pipeline that combines traditional financial analysis with modern machine learning techniques. The system uses multi-agent strategies (Growth, Value, Risk) to create diversified portfolios while accounting for realistic market frictions and transaction costs.

## Features

- **Automated Data Pipeline**: Loads and processes NYSE equity historical data from Excel files
- **Sector Classification**: Automatically tags stocks with sector information using Yahoo Finance API
- **Time-Varying Correlation Analysis**: Estimates correlations and regime shifts using shrinkage covariance methods
- **Multi-Metric Efficiency**: Evaluates portfolios using Sharpe ratio, volatility, CVaR (Conditional Value at Risk), and maximum drawdown
- **Multi-Agent Allocation System**: Implements three distinct investment strategies:
  - Growth Agent: Focus on high-growth stocks
  - Value Agent: Emphasis on undervalued securities
  - Risk Agent: Risk-adjusted return optimization
- **Realistic Backtesting**: Includes transaction costs, slippage, and other market frictions
- **Optimization Loop**: Continuous portfolio improvement through evaluator-optimizer feedback

## Installation

### Prerequisites

Make sure you have Python 3.7+ installed. Install the required packages:

```bash
pip install scikit-learn pandas yfinance numpy matplotlib requests
```

### Required Libraries

- `pandas` - Data manipulation and analysis
- `yfinance` - Yahoo Finance API for stock data
- `numpy` - Numerical computations
- `scikit-learn` - Machine learning algorithms (ShrunkCovariance)
- `matplotlib` - Data visualization
- `requests` - HTTP library for API calls

## Usage

### Data Format

The system expects Excel data (`Data5.xlsx`) with the following columns:
- `ticker` - Stock ticker symbols
- `date` - Trading dates
- `close` - Closing prices

### Running the Analysis

1. **Data Loading and Preprocessing**:
   ```python
   df = pd.read_excel('Data5.xlsx')
   ```

2. **Sector Classification**:
   The system automatically fetches sector information for each ticker using Yahoo Finance API with built-in rate limiting.

3. **Correlation Analysis**:
   Computes time-varying correlations using a rolling window approach and applies shrinkage covariance estimation.

4. **Multi-Metric Evaluation**:
   Calculates key financial metrics:
   - **Sharpe Ratio**: Risk-adjusted returns
   - **Volatility**: Standard deviation of returns
   - **CVaR**: Conditional Value at Risk (5% quantile)
   - **Maximum Drawdown**: Largest peak-to-trough decline

5. **Multi-Agent Portfolio Allocation**:
   Three distinct agents contribute to portfolio decisions:
   - Growth Agent: Selects high-return assets
   - Value Agent: Incorporates P/E ratios for value investing
   - Risk Agent: Balances returns against volatility

6. **Backtesting with Frictions**:
   Realistic simulation including:
   - Transaction costs (0.1%)
   - Market slippage (0.2%)
   - Optimization feedback loop

## Key Components

### 1. Data Pipeline
- Automated Excel data ingestion
- Yahoo Finance API integration with rate limiting
- Sector tagging for diversification analysis

### 2. Risk Analysis
- Shrunk covariance matrix estimation
- Rolling correlation computation
- Multiple risk metrics (CVaR, drawdown, volatility)

### 3. Multi-Agent System
```python
def growth_agent(returns):
    return returns.mean()

def value_agent(returns, price_to_earnings):
    return returns.mean() / price_to_earnings

def risk_agent(returns, volatility):
    return returns.mean() / volatility
```

### 4. Backtesting Framework
- Transaction cost modeling
- Slippage simulation
- Performance evaluation with realistic frictions

## Output

The system generates:
- **Portfolio Allocation Report**: Weights for each strategy and combined allocation
- **Performance Metrics**: Comprehensive risk and return statistics
- **Visualization**: Portfolio performance charts with cumulative returns
- **Optimized Allocations**: Refined portfolio weights after optimization loop

## Example Results

The notebook demonstrates portfolio performance visualization showing cumulative returns over time, accounting for transaction costs and market slippage.

## Configuration

### Key Parameters
- `window = 60`: Rolling correlation window (60 trading days)
- `transaction_cost = 0.001`: 0.1% transaction cost per trade
- `slippage = 0.002`: 0.2% market slippage
- `epochs = 10`: Number of optimization iterations

### Risk Management
- CVaR calculated at 5% confidence level
- Equal-weighted initial allocation for stability
- Continuous rebalancing through optimization loop

## Technical Approach

1. **Data Preprocessing**: Clean and structure NYSE equity data
2. **Feature Engineering**: Calculate returns, volatilities, and financial ratios
3. **Covariance Estimation**: Use shrinkage methods for robust correlation estimates
4. **Multi-Agent Decision Making**: Combine growth, value, and risk perspectives
5. **Portfolio Optimization**: Iterative improvement with realistic constraints
6. **Performance Evaluation**: Comprehensive backtesting with market frictions

## Future Enhancements

- Real-time data integration
- Additional asset classes (bonds, commodities, cryptocurrencies)
- Machine learning-based regime detection
- Alternative risk measures (VaR, Expected Shortfall)
- Advanced optimization algorithms (genetic algorithms, reinforcement learning)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request
