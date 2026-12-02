# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T07:22:26.135922+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0188` n `13`; crypto_alt avg `0.0183` n `240`; crypto_major avg `-0.0165` n `8`; equity avg `-0.146` n `168`; fx avg `-0.0001` n `6`; index avg `-0.0221` n `27`; metal avg `0.0354` n `21`; unknown avg `0.5603` n `1263`
- 1h: commodity avg `0.0015` n `13`; crypto_alt avg `0.1899` n `240`; crypto_major avg `-0.1472` n `8`; equity avg `-0.2225` n `168`; fx avg `0.0192` n `6`; index avg `-0.012` n `27`; metal avg `0.0235` n `21`; unknown avg `7.9684` n `1256`
- 4h: commodity avg `0.0821` n `13`; crypto_alt avg `0.3305` n `240`; crypto_major avg `0.2109` n `8`; equity avg `-0.3132` n `168`; fx avg `-0.0041` n `6`; index avg `-0.0674` n `27`; metal avg `0.3246` n `21`; unknown avg `9.4541` n `1224`
- 24h: commodity avg `0.9452` n `13`; crypto_alt avg `-0.8166` n `240`; crypto_major avg `-0.7967` n `8`; equity avg `0.7572` n `168`; fx avg `0.0146` n `6`; index avg `0.0969` n `27`; metal avg `-0.0437` n `21`; unknown avg `188.9461` n `1104`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0465`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0399`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0372`, n `668`, weak_sample_signal
