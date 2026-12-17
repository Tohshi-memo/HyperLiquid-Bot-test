# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T08:52:33.398748+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0331` n `13`; crypto_alt avg `0.0205` n `240`; crypto_major avg `-0.0834` n `8`; equity avg `0.1201` n `170`; fx avg `-0.0078` n `6`; index avg `0.0152` n `27`; metal avg `0.077` n `21`; unknown avg `0.049` n `1280`
- 1h: commodity avg `0.0325` n `13`; crypto_alt avg `0.2085` n `240`; crypto_major avg `-0.103` n `8`; equity avg `0.3822` n `170`; fx avg `0.0221` n `6`; index avg `0.0603` n `27`; metal avg `0.0109` n `21`; unknown avg `0.2836` n `1170`
- 4h: commodity avg `-0.0963` n `13`; crypto_alt avg `0.5128` n `240`; crypto_major avg `0.5086` n `8`; equity avg `0.5745` n `170`; fx avg `0.0035` n `6`; index avg `0.0905` n `27`; metal avg `0.1263` n `21`; unknown avg `0.2319` n `1152`
- 24h: commodity avg `1.042` n `13`; crypto_alt avg `2.3367` n `240`; crypto_major avg `1.5895` n `8`; equity avg `3.6121` n `170`; fx avg `-0.1331` n `6`; index avg `0.3363` n `27`; metal avg `0.4983` n `21`; unknown avg `1.9763` n `1097`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0445`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0409`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0401`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0272`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0265`, n `668`, weak_sample_signal
