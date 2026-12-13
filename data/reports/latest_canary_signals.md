# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T05:52:32.611755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `-0.0644` n `240`; crypto_major avg `0.0746` n `8`; equity avg `-0.0082` n `169`; fx avg `-0.001` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0024` n `21`; unknown avg `20.0537` n `1274`
- 1h: commodity avg `0.0003` n `13`; crypto_alt avg `0.5822` n `240`; crypto_major avg `0.6047` n `8`; equity avg `0.2848` n `169`; fx avg `0.0041` n `6`; index avg `0.0201` n `27`; metal avg `0.0169` n `21`; unknown avg `5.4078` n `1256`
- 4h: commodity avg `0.0114` n `13`; crypto_alt avg `0.8416` n `240`; crypto_major avg `1.4289` n `8`; equity avg `0.4431` n `169`; fx avg `-0.0043` n `6`; index avg `0.0266` n `27`; metal avg `0.0361` n `21`; unknown avg `0.4583` n `1238`
- 24h: commodity avg `0.0912` n `13`; crypto_alt avg `0.7539` n `240`; crypto_major avg `1.5112` n `8`; equity avg `0.6774` n `169`; fx avg `0.0099` n `6`; index avg `0.0351` n `27`; metal avg `0.0304` n `21`; unknown avg `111.6558` n `1089`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1541`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1426`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
