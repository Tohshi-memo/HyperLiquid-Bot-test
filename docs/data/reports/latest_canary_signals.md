# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T13:07:38.023868+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `76.33` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0048` n `13`; crypto_alt avg `0.0341` n `240`; crypto_major avg `-0.0089` n `8`; equity avg `-0.0031` n `169`; fx avg `-0.0227` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.1172` n `1263`
- 1h: commodity avg `-0.0145` n `13`; crypto_alt avg `0.1527` n `240`; crypto_major avg `0.2411` n `8`; equity avg `0.1094` n `169`; fx avg `-0.0045` n `6`; index avg `0.006` n `27`; metal avg `0.0061` n `21`; unknown avg `0.0358` n `1260`
- 4h: commodity avg `-0.0118` n `13`; crypto_alt avg `-0.4302` n `240`; crypto_major avg `-0.7726` n `8`; equity avg `-0.339` n `169`; fx avg `-0.0025` n `6`; index avg `-0.0249` n `27`; metal avg `0.0068` n `21`; unknown avg `1.3373` n `1220`
- 24h: commodity avg `0.0627` n `13`; crypto_alt avg `0.7033` n `240`; crypto_major avg `0.1771` n `8`; equity avg `0.2348` n `169`; fx avg `0.0056` n `6`; index avg `0.0258` n `27`; metal avg `0.0579` n `21`; unknown avg `3.4991` n `1107`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.174`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1492`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
