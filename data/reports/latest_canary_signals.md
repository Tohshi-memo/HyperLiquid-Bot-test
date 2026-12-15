# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T06:07:45.512381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.1503` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.9025` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.672` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0139` n `13`; crypto_alt avg `-0.1849` n `240`; crypto_major avg `-0.2313` n `8`; equity avg `0.0994` n `169`; fx avg `0.0079` n `6`; index avg `0.0187` n `27`; metal avg `-0.088` n `21`; unknown avg `0.5172` n `1240`
- 1h: commodity avg `0.0148` n `13`; crypto_alt avg `-0.7807` n `240`; crypto_major avg `-0.6646` n `8`; equity avg `0.0685` n `169`; fx avg `0.0051` n `6`; index avg `0.0263` n `27`; metal avg `-0.0396` n `21`; unknown avg `-0.047` n `1233`
- 4h: commodity avg `0.2354` n `13`; crypto_alt avg `-0.517` n `240`; crypto_major avg `-1.6103` n `8`; equity avg `0.54` n `169`; fx avg `0.1199` n `6`; index avg `0.0617` n `27`; metal avg `0.2922` n `21`; unknown avg `0.2897` n `1211`
- 24h: commodity avg `-0.387` n `13`; crypto_alt avg `-4.9867` n `240`; crypto_major avg `-5.064` n `8`; equity avg `-1.2763` n `169`; fx avg `0.0845` n `6`; index avg `-0.1721` n `27`; metal avg `-0.2836` n `21`; unknown avg `259.9336` n `963`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1567`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1388`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
