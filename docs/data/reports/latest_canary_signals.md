# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T17:07:34.104899+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0777` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0483` n `13`; crypto_alt avg `0.0941` n `240`; crypto_major avg `-0.3036` n `8`; equity avg `0.1408` n `170`; fx avg `0.0023` n `6`; index avg `0.0116` n `27`; metal avg `-0.0029` n `21`; unknown avg `0.1203` n `1261`
- 1h: commodity avg `-0.0642` n `13`; crypto_alt avg `0.7688` n `240`; crypto_major avg `0.6526` n `8`; equity avg `0.575` n `170`; fx avg `0.0175` n `6`; index avg `0.0657` n `27`; metal avg `0.1134` n `21`; unknown avg `0.2149` n `1263`
- 4h: commodity avg `0.2366` n `13`; crypto_alt avg `1.7482` n `240`; crypto_major avg `2.1944` n `8`; equity avg `1.901` n `170`; fx avg `-0.0676` n `6`; index avg `0.2037` n `27`; metal avg `0.1167` n `21`; unknown avg `30.1497` n `1249`
- 24h: commodity avg `0.0205` n `13`; crypto_alt avg `-0.005` n `240`; crypto_major avg `-1.1691` n `8`; equity avg `0.8929` n `170`; fx avg `-0.0519` n `6`; index avg `0.1384` n `27`; metal avg `-0.2022` n `21`; unknown avg `279.6358` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
