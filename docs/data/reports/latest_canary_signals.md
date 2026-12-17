# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T07:52:27.137995+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0058` n `13`; crypto_alt avg `0.0313` n `240`; crypto_major avg `-0.0156` n `8`; equity avg `-0.0383` n `170`; fx avg `-0.0027` n `6`; index avg `0.0122` n `27`; metal avg `-0.0261` n `21`; unknown avg `-0.1504` n `1278`
- 1h: commodity avg `0.0028` n `13`; crypto_alt avg `0.0192` n `240`; crypto_major avg `0.1692` n `8`; equity avg `-0.1898` n `170`; fx avg `0.0265` n `6`; index avg `-0.0166` n `27`; metal avg `-0.0277` n `21`; unknown avg `-0.3233` n `1260`
- 4h: commodity avg `-0.1502` n `13`; crypto_alt avg `0.519` n `240`; crypto_major avg `0.5523` n `8`; equity avg `0.4034` n `170`; fx avg `-0.0382` n `6`; index avg `0.0559` n `27`; metal avg `0.1451` n `21`; unknown avg `-0.5197` n `1214`
- 24h: commodity avg `0.8472` n `13`; crypto_alt avg `1.6783` n `240`; crypto_major avg `1.442` n `8`; equity avg `3.3186` n `170`; fx avg `-0.121` n `6`; index avg `0.2937` n `27`; metal avg `0.325` n `21`; unknown avg `1.7862` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0594`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0464`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0406`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0286`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0284`, n `668`, weak_sample_signal
