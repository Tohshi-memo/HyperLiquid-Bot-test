# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T17:37:29.963965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `0.1176` n `239`; crypto_major avg `0.1784` n `8`; equity avg `0.1243` n `168`; fx avg `0.0045` n `6`; index avg `0.0149` n `27`; metal avg `0.0055` n `20`; unknown avg `41.0646` n `1267`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.0714` n `239`; crypto_major avg `-0.0808` n `8`; equity avg `0.2085` n `168`; fx avg `0.0033` n `6`; index avg `0.0045` n `27`; metal avg `0.0051` n `20`; unknown avg `1.6202` n `1231`
- 4h: commodity avg `-0.0056` n `13`; crypto_alt avg `0.5248` n `239`; crypto_major avg `0.7393` n `8`; equity avg `0.5947` n `168`; fx avg `0.0119` n `6`; index avg `0.0472` n `27`; metal avg `0.0634` n `20`; unknown avg `2.7719` n `1211`
- 24h: commodity avg `0.0765` n `13`; crypto_alt avg `0.7407` n `239`; crypto_major avg `1.5406` n `8`; equity avg `2.0251` n `168`; fx avg `0.0283` n `6`; index avg `0.236` n `27`; metal avg `0.0661` n `20`; unknown avg `85.1287` n `1044`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
