# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T12:52:31.247838+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `76.33` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0121` n `13`; crypto_alt avg `-0.0093` n `240`; crypto_major avg `-0.0297` n `8`; equity avg `0.039` n `169`; fx avg `-0.001` n `6`; index avg `0.0018` n `27`; metal avg `0.0035` n `21`; unknown avg `0.5233` n `1277`
- 1h: commodity avg `-0.0117` n `13`; crypto_alt avg `-0.0664` n `240`; crypto_major avg `0.0084` n `8`; equity avg `0.0917` n `169`; fx avg `0.019` n `6`; index avg `0.0066` n `27`; metal avg `0.0124` n `21`; unknown avg `197.2926` n `1242`
- 4h: commodity avg `-0.0116` n `13`; crypto_alt avg `-0.4552` n `240`; crypto_major avg `-0.9004` n `8`; equity avg `-0.3357` n `169`; fx avg `0.0187` n `6`; index avg `-0.0219` n `27`; metal avg `0.0137` n `21`; unknown avg `202.399` n `1220`
- 24h: commodity avg `0.0638` n `13`; crypto_alt avg `0.6504` n `240`; crypto_major avg `0.2561` n `8`; equity avg `0.2335` n `169`; fx avg `0.0319` n `6`; index avg `0.0234` n `27`; metal avg `0.0619` n `21`; unknown avg `3.7457` n `1103`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1797`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1494`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
