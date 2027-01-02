# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T15:37:40.083680+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.81` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.182` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.8884` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8382` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.2852` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `-0.6762` n `240`; crypto_major avg `-0.7042` n `8`; equity avg `-0.1709` n `212`; fx avg `0.0034` n `6`; index avg `-0.0239` n `27`; metal avg `-0.0412` n `21`; unknown avg `9.7834` n `1558`
- 1h: commodity avg `0.2534` n `13`; crypto_alt avg `-1.2301` n `240`; crypto_major avg `-1.3442` n `8`; equity avg `-0.3915` n `212`; fx avg `-0.0036` n `6`; index avg `-0.059` n `27`; metal avg `-0.1012` n `21`; unknown avg `12.4066` n `1532`
- 4h: commodity avg `0.2295` n `13`; crypto_alt avg `-1.2342` n `240`; crypto_major avg `-1.9525` n `8`; equity avg `-0.5646` n `212`; fx avg `-0.0209` n `6`; index avg `-0.0641` n `27`; metal avg `-0.1143` n `21`; unknown avg `13.5057` n `1502`
- 24h: commodity avg `3.2024` n `13`; crypto_alt avg `-6.1095` n `240`; crypto_major avg `-5.679` n `8`; equity avg `-2.7349` n `212`; fx avg `-0.0587` n `6`; index avg `-0.3631` n `27`; metal avg `-0.2796` n `21`; unknown avg `2.8221` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.337`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.2052`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.203`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1969`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1777`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.152`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
