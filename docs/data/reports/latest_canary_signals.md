# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T12:07:31.316955+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.24` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.1427` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `2.1019` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0113` n `13`; crypto_alt avg `0.2521` n `240`; crypto_major avg `0.3468` n `8`; equity avg `0.2676` n `169`; fx avg `-0.0133` n `6`; index avg `0.0383` n `27`; metal avg `-0.0088` n `21`; unknown avg `0.1912` n `1252`
- 1h: commodity avg `0.0484` n `13`; crypto_alt avg `0.3283` n `240`; crypto_major avg `0.3124` n `8`; equity avg `0.0593` n `169`; fx avg `-0.0049` n `6`; index avg `-0.0` n `27`; metal avg `-0.0805` n `21`; unknown avg `0.3265` n `1252`
- 4h: commodity avg `-0.2364` n `13`; crypto_alt avg `1.5072` n `240`; crypto_major avg `2.0036` n `8`; equity avg `-0.1391` n `169`; fx avg `0.0053` n `6`; index avg `-0.0319` n `27`; metal avg `-0.0983` n `21`; unknown avg `8.1522` n `1212`
- 24h: commodity avg `-0.4054` n `13`; crypto_alt avg `-2.8132` n `240`; crypto_major avg `-2.4819` n `8`; equity avg `-1.2585` n `169`; fx avg `0.0891` n `6`; index avg `-0.1663` n `27`; metal avg `-0.0839` n `21`; unknown avg `8.2897` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
