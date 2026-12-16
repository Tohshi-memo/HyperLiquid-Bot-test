# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T17:07:43.422737+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2294` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.0361` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8925` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0876` n `13`; crypto_alt avg `0.0598` n `240`; crypto_major avg `0.0719` n `8`; equity avg `-0.036` n `169`; fx avg `0.0077` n `6`; index avg `0.01` n `27`; metal avg `-0.0081` n `21`; unknown avg `0.3577` n `1267`
- 1h: commodity avg `0.122` n `13`; crypto_alt avg `0.2118` n `240`; crypto_major avg `0.2666` n `8`; equity avg `0.7009` n `169`; fx avg `-0.003` n `6`; index avg `0.104` n `27`; metal avg `0.0157` n `21`; unknown avg `0.5298` n `1267`
- 4h: commodity avg `0.1724` n `13`; crypto_alt avg `-1.4467` n `240`; crypto_major avg `-2.057` n `8`; equity avg `-0.6076` n `169`; fx avg `0.0261` n `6`; index avg `-0.0209` n `27`; metal avg `-0.1645` n `21`; unknown avg `-0.025` n `1253`
- 24h: commodity avg `0.8042` n `13`; crypto_alt avg `-0.8078` n `240`; crypto_major avg `-2.637` n `8`; equity avg `0.4995` n `169`; fx avg `-0.0249` n `6`; index avg `0.035` n `27`; metal avg `-0.6048` n `21`; unknown avg `1.8915` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1667`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1522`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
