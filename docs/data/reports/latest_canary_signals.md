# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T20:07:33.289186+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0283` n `13`; crypto_alt avg `0.0244` n `240`; crypto_major avg `-0.0648` n `8`; equity avg `0.0249` n `206`; fx avg `-0.0042` n `6`; index avg `0.0027` n `27`; metal avg `-0.0` n `21`; unknown avg `0.3471` n `1341`
- 1h: commodity avg `0.0288` n `13`; crypto_alt avg `0.301` n `240`; crypto_major avg `0.1318` n `8`; equity avg `0.0916` n `206`; fx avg `-0.0042` n `6`; index avg `0.0059` n `27`; metal avg `-0.0005` n `21`; unknown avg `5.2316` n `1341`
- 4h: commodity avg `0.05` n `13`; crypto_alt avg `0.0908` n `240`; crypto_major avg `0.0935` n `8`; equity avg `0.0041` n `203`; fx avg `-0.0049` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0116` n `21`; unknown avg `0.7435` n `1291`
- 24h: commodity avg `-0.0711` n `13`; crypto_alt avg `-0.186` n `240`; crypto_major avg `-0.2411` n `8`; equity avg `-0.022` n `203`; fx avg `0.0519` n `6`; index avg `0.0043` n `27`; metal avg `-0.0221` n `21`; unknown avg `116.8161` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
