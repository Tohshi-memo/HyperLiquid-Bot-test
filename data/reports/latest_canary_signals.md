# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T01:07:47.039494+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5756` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.1392` n `240`; crypto_major avg `-0.2918` n `8`; equity avg `-0.0777` n `170`; fx avg `0.0009` n `6`; index avg `-0.009` n `27`; metal avg `0.0002` n `21`; unknown avg `0.3661` n `1259`
- 1h: commodity avg `-0.0112` n `13`; crypto_alt avg `0.4518` n `240`; crypto_major avg `0.6401` n `8`; equity avg `0.1852` n `170`; fx avg `0.003` n `6`; index avg `0.0042` n `27`; metal avg `0.0159` n `21`; unknown avg `0.0074` n `1261`
- 4h: commodity avg `-0.0432` n `13`; crypto_alt avg `1.0632` n `240`; crypto_major avg `1.6311` n `8`; equity avg `0.4314` n `170`; fx avg `0.0549` n `6`; index avg `-0.0055` n `27`; metal avg `0.0555` n `21`; unknown avg `163.5921` n `1231`
- 24h: commodity avg `-0.0496` n `13`; crypto_alt avg `1.7858` n `240`; crypto_major avg `3.1646` n `8`; equity avg `2.9164` n `170`; fx avg `0.0133` n `6`; index avg `0.211` n `27`; metal avg `-0.0626` n `21`; unknown avg `210.1021` n `963`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
