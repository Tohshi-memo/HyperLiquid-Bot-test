# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T01:07:24.506044+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.004` n `13`; crypto_alt avg `0.0693` n `240`; crypto_major avg `-0.0817` n `8`; equity avg `0.0937` n `169`; fx avg `-0.0004` n `6`; index avg `0.006` n `27`; metal avg `-0.0005` n `21`; unknown avg `19.0181` n `1251`
- 1h: commodity avg `-0.0046` n `13`; crypto_alt avg `-0.2039` n `240`; crypto_major avg `0.1005` n `8`; equity avg `0.1304` n `169`; fx avg `0.007` n `6`; index avg `0.0403` n `27`; metal avg `-0.0022` n `21`; unknown avg `0.3313` n `1249`
- 4h: commodity avg `0.0303` n `13`; crypto_alt avg `1.1806` n `240`; crypto_major avg `0.4423` n `8`; equity avg `0.1704` n `169`; fx avg `0.0323` n `6`; index avg `-0.0915` n `27`; metal avg `-0.0077` n `21`; unknown avg `40.7843` n `1221`
- 24h: commodity avg `0.0528` n `13`; crypto_alt avg `2.2358` n `240`; crypto_major avg `-0.5445` n `8`; equity avg `0.9421` n `169`; fx avg `0.0386` n `6`; index avg `-0.0026` n `27`; metal avg `0.0048` n `21`; unknown avg `249.4645` n `1050`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
