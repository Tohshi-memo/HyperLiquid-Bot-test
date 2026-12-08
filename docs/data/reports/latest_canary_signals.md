# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T03:07:39.380688+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.2696` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.3198` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0537` n `13`; crypto_alt avg `-0.1772` n `240`; crypto_major avg `-0.3267` n `8`; equity avg `0.2703` n `169`; fx avg `0.0165` n `6`; index avg `0.0232` n `27`; metal avg `0.0321` n `21`; unknown avg `0.2195` n `1252`
- 1h: commodity avg `0.0121` n `13`; crypto_alt avg `0.1061` n `240`; crypto_major avg `-0.2929` n `8`; equity avg `0.5166` n `169`; fx avg `0.0351` n `6`; index avg `0.0627` n `27`; metal avg `-0.0755` n `21`; unknown avg `0.4944` n `1254`
- 4h: commodity avg `0.0206` n `13`; crypto_alt avg `0.0328` n `240`; crypto_major avg `-1.2007` n `8`; equity avg `1.0689` n `169`; fx avg `0.0426` n `6`; index avg `0.1191` n `27`; metal avg `0.0807` n `21`; unknown avg `40.8887` n `1240`
- 24h: commodity avg `-1.0944` n `13`; crypto_alt avg `-0.2287` n `240`; crypto_major avg `-2.6367` n `8`; equity avg `1.7729` n `169`; fx avg `0.0304` n `6`; index avg `-0.0835` n `27`; metal avg `-0.1973` n `21`; unknown avg `17.0227` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
