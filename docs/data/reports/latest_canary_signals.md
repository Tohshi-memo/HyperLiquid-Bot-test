# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T13:52:37.960498+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.9725` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.8286` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0381` n `13`; crypto_alt avg `-0.1668` n `240`; crypto_major avg `0.0602` n `8`; equity avg `0.0407` n `169`; fx avg `0.0047` n `6`; index avg `0.0107` n `27`; metal avg `-0.0089` n `21`; unknown avg `0.3096` n `1278`
- 1h: commodity avg `0.0652` n `13`; crypto_alt avg `-0.6325` n `240`; crypto_major avg `-0.2047` n `8`; equity avg `-0.3585` n `169`; fx avg `0.0153` n `6`; index avg `-0.0444` n `27`; metal avg `-0.1452` n `21`; unknown avg `0.1246` n `1262`
- 4h: commodity avg `0.0733` n `13`; crypto_alt avg `0.5057` n `240`; crypto_major avg `1.8382` n `8`; equity avg `0.0096` n `169`; fx avg `0.0303` n `6`; index avg `-0.003` n `27`; metal avg `-0.1343` n `21`; unknown avg `72.7229` n `1252`
- 24h: commodity avg `-0.2125` n `13`; crypto_alt avg `-3.1985` n `240`; crypto_major avg `-2.5509` n `8`; equity avg `-1.2241` n `169`; fx avg `0.1404` n `6`; index avg `-0.1956` n `27`; metal avg `-0.3494` n `21`; unknown avg `80.9168` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.14`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
