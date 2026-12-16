# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T17:37:27.613053+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8759` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7874` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0586` n `13`; crypto_alt avg `-0.2937` n `240`; crypto_major avg `-0.1945` n `8`; equity avg `0.0215` n `169`; fx avg `-0.0112` n `6`; index avg `0.0067` n `27`; metal avg `0.006` n `21`; unknown avg `0.1297` n `1279`
- 1h: commodity avg `0.0419` n `13`; crypto_alt avg `0.0579` n `240`; crypto_major avg `0.4678` n `8`; equity avg `0.7066` n `169`; fx avg `0.0047` n `6`; index avg `0.0896` n `27`; metal avg `0.0992` n `21`; unknown avg `1.19` n `1265`
- 4h: commodity avg `0.0297` n `13`; crypto_alt avg `-1.9696` n `240`; crypto_major avg `-1.885` n `8`; equity avg `-0.6235` n `169`; fx avg `-0.0217` n `6`; index avg `-0.0091` n `27`; metal avg `-0.0976` n `21`; unknown avg `-0.4671` n `1253`
- 24h: commodity avg `0.8509` n `13`; crypto_alt avg `-1.0948` n `240`; crypto_major avg `-2.781` n `8`; equity avg `0.5291` n `169`; fx avg `-0.0286` n `6`; index avg `0.0673` n `27`; metal avg `-0.6525` n `21`; unknown avg `1.5339` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1802`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.17`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0513`, n `668`, weak_sample_signal
