# RMT-and-Market-Phase-Transitions

This project applies **Random Matrix Theory (RMT)**, a branch of mathematics originally developed to study the energy levels of heavy atomic nuclei, to financial time-series data. By comparing the empirical eigenvalue spectrum of correlation matrices against the theoretical **Marchenko-Pastur distribution** (or the RMT null hypothesis for pure noise), we can identify statistical structure in two significantly different financial systems:

1. **S&P 500 Equities**: a high-dimensional, noisy cross-section of stock returns
2. **U.S. Treasury Yield Curve**: a low-dimensional, highly structured macroeconomic signal

The central original contribution is a **rolling spectral gap analysis**: by tracking the distance between the largest eigenvalue and the RMT noise bulk through time, we construct a mathematical precursor signal to market stress events, treating the market as a physical system capable of phase transitions.

**Datasets:**
- Stock OHLCV data via Yahoo Finance (2000–2024)
- Treasury yield curve data via FRED (2000–2024)
