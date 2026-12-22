# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T13:22:33.483862+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0968` n `13`; crypto_alt avg `-0.1669` n `240`; crypto_major avg `-0.0814` n `8`; equity avg `-0.1117` n `188`; fx avg `0.0361` n `6`; index avg `0.0024` n `27`; metal avg `0.0326` n `21`; unknown avg `0.6861` n `1364`
- 1h: commodity avg `0.2615` n `13`; crypto_alt avg `-0.4327` n `240`; crypto_major avg `-0.4769` n `8`; equity avg `-0.572` n `188`; fx avg `0.0086` n `6`; index avg `-0.0535` n `27`; metal avg `-0.1042` n `21`; unknown avg `0.2029` n `1344`
- 4h: commodity avg `0.4187` n `13`; crypto_alt avg `-1.1579` n `240`; crypto_major avg `-0.8121` n `8`; equity avg `-1.0175` n `188`; fx avg `0.0177` n `6`; index avg `-0.1093` n `27`; metal avg `-0.2034` n `21`; unknown avg `0.1781` n `1228`
- 24h: commodity avg `1.0411` n `13`; crypto_alt avg `-1.5956` n `240`; crypto_major avg `-0.7002` n `8`; equity avg `-3.2144` n `187`; fx avg `0.076` n `6`; index avg `-0.3572` n `27`; metal avg `-0.527` n `21`; unknown avg `0.6582` n `996`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
