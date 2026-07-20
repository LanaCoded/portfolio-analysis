# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with the Portfolio Analysis Tools.

## Project Overview

This repository contains tools for portfolio analysis, performance measurement, and risk analysis including Value at Risk (VaR) and Conditional Value at Risk (CVaR) calculations. The tools help investors evaluate portfolio performance, understand risk profiles, and generate executive summary reports.

### Key Features
- **Performance Metrics Calculation**: Computes total return, annualized Sharpe ratio, and maximum drawdown
- **Risk Management Analytics**: Calculates Value at Risk (VaR) and Conditional Value at Risk (CVaR) at configurable confidence levels
- **Visualization Tools**: Creates charts for cumulative returns and return distributions with risk overlays
- **Executive Reporting**: Generates formatted text reports summarizing key performance and risk metrics
- **Flexible Input**: Supports custom ticker symbols, allocations, date ranges, and investment amounts

### Project Structure
```
portfolio_analysis/
├── portfolio_analysis.ipynb  # Main Jupyter notebook with portfolio analysis tools
└── (other files as needed)
```

### Core Functions

#### 1. Basic Portfolio Analysis
```python
def analyze_portfolio(tickers, weights, start_date, end_date):
    """
    Analyzes portfolio performance and generates visualizations.
    
    Parameters:
    -----------
    tickers : list
        List of stock ticker symbols (e.g., ['AAPL', 'MSFT', 'GOOGL', 'AMZN'])
    weights : list
        List of portfolio weights corresponding to tickers (should sum to 1.0)
    start_date : str
        Start date for analysis in 'YYYY-MM-DD' format
    end_date : str
        End date for analysis in 'YYYY-MM-DD' format
        
    Returns:
    --------
    None (displays plots and prints metrics)
    """
```

#### 2. Enhanced Portfolio Analysis with Risk Metrics
```python  
def analyze_portfolio(tickers, weights, start_date, end_date, investment=100000):
    """
    Enhanced version that includes VaR and CVaR risk calculations.
    
    Additional Parameters:
    ---------------------
    investment : float
        Initial portfolio investment amount in USD (default: 100000)
        
    Calculates and displays:
    - Performance metrics (total return, Sharpe ratio, max drawdown)
    - Risk metrics (VaR and CVaR at 95% confidence level)
    - Visualizations of returns distribution with risk thresholds
    """
```

#### 3. Executive Report Generation
```python
def generate_report(total_return, sharpe, max_dd, var_95, cvar_95, investment):
    """
    Generates a formatted executive summary report.
    
    Parameters:
    -----------
    total_return : float
        Portfolio total return as decimal (e.g., 0.245 for 24.5%)
    sharpe : float
        Annualized Sharpe ratio
    max_dd : float
        Maximum drawdown as decimal (e.g., -0.123 for -12.3%)
    var_95 : float
        Value at Risk at 95% confidence level (as decimal)
    cvar_95 : float
        Conditional Value at Risk at 95% confidence level (as decimal)
    investment : float
        Initial investment amount
        
    Returns:
    --------
    None (prints formatted report to console)
    """
```

### How to Run
1. Install required dependencies (see below)
2. Open the Jupyter notebook:
   ```bash
   jupyter notebook portfolio_analysis/portfolio_analysis.ipynb
   ```
3. Execute cells sequentially to run the analysis
4. Modify parameters in the execution blocks to analyze different portfolios

### Dependencies
- yfinance: For downloading financial data
- pandas: Data manipulation and analysis
- numpy: Numerical computations
- matplotlib: Data visualization

Install via:
```bash
pip install yfinance pandas numpy matplotlib
```

### Usage Examples

#### Basic Usage
The notebook contains example usage with:
- **Tickers**: ["AAPL", "MSFT", "GOOGL", "AMZN"]
- **Allocation**: [0.3, 0.3, 0.2, 0.2] (30% AAPL, 30% MSFT, 20% GOOGL, 20% AMZN)
- **Date Range**: "2025-01-01" to "2026-05-01"
- **Investment**: $100,000 (in enhanced version)

#### Customization
Users can easily modify:
- Ticker symbols to analyze different stocks, ETFs, or indices
- Allocation weights to test different portfolio strategies
- Date ranges to analyze different historical periods
- Investment amount to scale risk calculations to different portfolio sizes
- Confidence levels for VaR/CVaR calculations (currently hardcoded at 95%)

### Key Concepts Explained

#### Performance Metrics
- **Total Return**: The percentage gain or loss over the entire analysis period
- **Annualized Sharpe Ratio**: Measures risk-adjusted return (higher is better). Assumes 252 trading days per year and 0% risk-free rate
- **Maximum Drawdown**: The largest peak-to-trough decline in portfolio value (expressed as a negative percentage)

#### Risk Metrics
- **Value at Risk (VaR)**: Estimates the maximum potential loss over a given time period at a specific confidence level. For example, a 95% VaR of -1.8% means there's a 95% confidence that daily losses will not exceed 1.8%
- **Conditional Value at Risk (CVaR)**: Also known as Expected Shortfall, measures the average loss expected when losses exceed the VaR threshold. Provides insight into tail risk beyond the VaR cutoff

### Visualization Outputs

#### 1. Cumulative Returns Chart
- Shows portfolio growth over time as a percentage
- Compares strategy performance against a simple buy-and-hold benchmark (in enhanced versions)

#### 2. Return Distribution Histogram
- Displays the frequency distribution of daily returns
- Includes vertical lines marking VaR and CVaR thresholds
- Helps visualize the tail risk characteristics of the portfolio

### Data Requirements
The analysis relies on historical price data obtained via yfinance. For accurate results:
- Use valid ticker symbols recognized by Yahoo Finance
- Ensure sufficient historical data exists for the selected date range
- Consider that some securities may have limited history (especially newer IPOs)

### Implementation Details

#### Data Processing
1. **Data Download**: Uses yfinance to fetch historical OHLCV data
2. **Price Adjustment**: Prioritizes 'Adj Close' for accurate total return calculations, falls back to 'Close' if needed
3. **Return Calculation**: Computes simple periodic returns: `(Price_t / Price_{t-1}) - 1`
4. **Portfolio Returns**: Calculates weighted average of individual asset returns

#### Risk Calculations
1. **VaR Calculation**:
   - Sorts historical returns from worst to best
   - Finds the percentile corresponding to (1 - confidence_level)
   - For 95% confidence: finds the 5th percentile worst return
   
2. **CVaR Calculation**:
   - Takes the average of all returns worse than or equal to the VaR threshold
   - Represents expected loss in the worst-case scenarios

#### Output Formatting
- Returns expressed as percentages for readability
- Risk amounts shown in both percentage and dollar terms
- Clear separation of performance, risk, and insight sections in reports
- Conditional insights based on Sharpe ratio thresholds (>1.0 indicates good risk-adjusted returns)

### Customization Guide

#### Modifying Core Analysis
To change the calculation methodology:
1. **Return Calculation**: Edit the `returns = data.pct_change().dropna()` line
2. **Risk Metrics**: Modify the percentile calculations in the VaR/CVaR sections
3. **Performance Metrics**: Adjust the Sharpe ratio annualization factor (currently 252)

#### Enhancing Visualization
To customize plots:
1. **Figure Size**: Modify `plt.figure(figsize=(width, height))` parameters
2. **Colors**: Change color parameters in plot functions
3. **Labels**: Update axis labels and titles as needed
4. **Grids/Legends**: Modify grid appearance and legend settings

#### Adding New Metrics
To incorporate additional risk or performance measures:
1. Calculate desired metric after returns computation
2. Add to print/display outputs in the analysis functions
3. Include in the generate_report function if appropriate for executive summary

### Practical Applications

#### Portfolio Optimization
- Test different asset allocations to optimize risk-adjusted returns
- Compare performance of various investment strategies
- Evaluate impact of diversification across sectors/asset classes

#### Risk Management
- Quantify tail risk exposure through VaR and CVaR metrics
- Monitor changing risk profiles over different market regimes
- Set risk limits based on statistical risk measures

#### Performance Attribution
- Decompose returns to understand drivers of performance
- Compare against benchmarks to evaluate skill vs. market exposure
- Analyze consistency of returns through distribution analysis

### Limitations and Considerations

#### Data Limitations
- Relies on historical data which may not predict future performance
- Survivorship bias may affect delisted securities
- Corporate actions (splits, dividends) handled via adjusted close prices

#### Model Assumptions
- Returns are assumed to be independently distributed (may not hold in reality)
- Normal distribution assumptions implicit in some metrics
- 252 trading days per year assumption for annualization
- 0% risk-free rate used in Sharpe ratio calculation

#### Practical Constraints
- Does not account for transaction costs, taxes, or liquidity constraints
- Assumes continuous reinvestment and fractional share trading
- No modeling of market impact for large position changes

### Best Practices for Use

#### Validation
- Test multiple time periods to assess robustness
- Compare against relevant benchmarks
- Consider out-of-sample testing to avoid overfitting

#### Interpretation
- Focus on risk-adjusted returns (Sharpe ratio) rather than returns alone
- Consider both volatility and tail risk when assessing safety
- Use drawdown metrics to understand worst-case scenarios

#### Decision Making
- Use insights to inform, not dictate, investment decisions
- Combine quantitative analysis with qualitative fundamental research
- Consider investment horizon, liquidity needs, and personal risk tolerance

### Extending the Toolkit

#### Additional Risk Metrics
- Sortino Ratio (downside deviation focus)
- Maximum Drawdown Duration
- Calmar Ratio (return to max drawdown ratio)
- Value at Risk with different methodologies (parametric, Monte Carlo)

#### Enhanced Features
- Factor model exposures (size, value, momentum, etc.)
- Sector and geographic attribution
- Scenario analysis and stress testing
- Monte Carlo simulation for forward-looking projections

#### Reporting Improvements
- Interactive dashboards with parameter controls
- Export capabilities to PDF, Excel, or HTML
- Comparative analysis of multiple portfolios
- Rolling window analysis for time-varying metrics

### Troubleshooting

#### Common Issues
1. **Data Download Failures**:
   - Check internet connectivity and Yahoo Finance accessibility
   - Verify ticker symbols are correct and active
   - Try alternative data sources if yfinance fails
   
2. **Calculation Errors**:
   - Ensure weights sum to approximately 1.0 (function may normalize)
   - Verify date formats are correct ('YYYY-MM-DD')
   - Check for sufficient data overlap between assets

3. **Visualization Problems**:
   - Confirm matplotlib backend compatibility
   - Check figure display settings in your environment
   - Verify data arrays have proper dimensions for plotting

#### Getting Assistance
- Consult the inline documentation in each function
- Review the example implementations in the notebook cells
- Refer to financial literature for deeper understanding of metrics
- Experiment with small, well-known portfolios to validate calculations

This toolkit provides a solid foundation for portfolio analysis that can be extended and customized for various investment analysis needs, from academic research to practical portfolio management decision-making.