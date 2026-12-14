# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T22:37:32.283493+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.9649` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9557` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.2671` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0242` n `13`; crypto_alt avg `-0.7231` n `240`; crypto_major avg `-1.1007` n `8`; equity avg `-0.2366` n `169`; fx avg `-0.01` n `6`; index avg `-0.0186` n `27`; metal avg `-0.0271` n `21`; unknown avg `0.1979` n `1275`
- 1h: commodity avg `-0.0951` n `13`; crypto_alt avg `-1.1855` n `240`; crypto_major avg `-1.2891` n `8`; equity avg `-0.3666` n `169`; fx avg `-0.0072` n `6`; index avg `-0.022` n `27`; metal avg `-0.0033` n `21`; unknown avg `0.0247` n `1259`
- 4h: commodity avg `-0.2469` n `13`; crypto_alt avg `-1.9454` n `240`; crypto_major avg `-2.065` n `8`; equity avg `-1.0362` n `169`; fx avg `0.0006` n `6`; index avg `-0.1001` n `27`; metal avg `-0.1093` n `21`; unknown avg `0.3132` n `1199`
- 24h: commodity avg `-0.1801` n `13`; crypto_alt avg `-2.8871` n `240`; crypto_major avg `-3.2317` n `8`; equity avg `-2.0911` n `169`; fx avg `-0.1528` n `6`; index avg `-0.1766` n `27`; metal avg `-0.9105` n `21`; unknown avg `0.5226` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
