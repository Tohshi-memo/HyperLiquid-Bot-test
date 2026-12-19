# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T13:37:25.830521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `-0.1308` n `240`; crypto_major avg `-0.1481` n `8`; equity avg `-0.0188` n `170`; fx avg `0.0031` n `6`; index avg `-0.0029` n `27`; metal avg `0.0099` n `21`; unknown avg `0.0221` n `1288`
- 1h: commodity avg `0.0338` n `13`; crypto_alt avg `-0.0758` n `240`; crypto_major avg `-0.0168` n `8`; equity avg `0.0254` n `170`; fx avg `0.0031` n `6`; index avg `0.0128` n `27`; metal avg `-0.0183` n `21`; unknown avg `0.7357` n `1270`
- 4h: commodity avg `0.0286` n `13`; crypto_alt avg `-0.5303` n `240`; crypto_major avg `-0.1901` n `8`; equity avg `-0.0313` n `170`; fx avg `-0.0001` n `6`; index avg `0.003` n `27`; metal avg `-0.0218` n `21`; unknown avg `4.7864` n `1230`
- 24h: commodity avg `-0.0175` n `13`; crypto_alt avg `4.536` n `240`; crypto_major avg `6.4382` n `8`; equity avg `3.2615` n `170`; fx avg `-0.0546` n `6`; index avg `0.2362` n `27`; metal avg `0.2853` n `21`; unknown avg `9.8967` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
