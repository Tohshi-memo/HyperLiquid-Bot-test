# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T20:37:11.668700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0043` n `13`; crypto_alt avg `-0.108` n `240`; crypto_major avg `-0.013` n `8`; equity avg `0.0014` n `170`; fx avg `-0.0042` n `6`; index avg `0.0002` n `27`; metal avg `-0.0041` n `21`; unknown avg `-0.0637` n `1291`
- 1h: commodity avg `-0.034` n `13`; crypto_alt avg `0.0937` n `240`; crypto_major avg `0.1326` n `8`; equity avg `0.0677` n `170`; fx avg `-0.0008` n `6`; index avg `0.0118` n `27`; metal avg `0.0029` n `21`; unknown avg `0.7749` n `1257`
- 4h: commodity avg `-0.0437` n `13`; crypto_alt avg `0.2573` n `240`; crypto_major avg `0.7941` n `8`; equity avg `0.2653` n `170`; fx avg `0.0059` n `6`; index avg `0.0205` n `27`; metal avg `0.0186` n `21`; unknown avg `0.2726` n `1223`
- 24h: commodity avg `-0.0` n `13`; crypto_alt avg `-0.3426` n `240`; crypto_major avg `0.2834` n `8`; equity avg `-0.1748` n `170`; fx avg `0.0066` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0001` n `21`; unknown avg `-0.2791` n `1010`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.082`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0742`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0694`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0657`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0612`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0579`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0556`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0548`, n `669`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0531`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0523`, n `669`, weak_sample_signal
